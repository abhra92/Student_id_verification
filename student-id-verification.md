# Student ID Verification Platform Design

## Overview

The Student ID Verification Platform provides free access to students by verifying their college ID cards through an automated OCR-based system with manual admin review fallback. The platform enables students to unlock free tier access by uploading their student ID, which gets processed through OCR extraction and verification workflows.

### Core Value Proposition

- **Free Student Access**: Verified students get access to free tier services
- **Automated Verification**: OCR-based ID verification with 85%+ confidence auto-approval
- **Admin Oversight**: Manual review dashboard for edge cases and fraud prevention
- **Privacy-First**: Encrypted storage with automatic cleanup policies

## Technology Stack & Dependencies

### Frontend Stack

- **Framework**: Next.js 15 (App Router, TypeScript)
- **Styling**: Tailwind CSS + shadcn/ui components
- **State Management**: React Query (TanStack) for server state
- **UI Components**: lucide-react icons, Recharts for analytics
- **File Upload**: Native HTML5 with drag-and-drop support

### Backend Stack

- **Runtime**: Node.js with Next.js API routes
- **Database**: PostgreSQL with Prisma ORM
- **File Storage**: AWS S3 (production) / Local storage (development)
- **OCR Engine**: Tesseract.js (MVP) → Google Vision API (production)
- **Background Jobs**: BullMQ with Redis queue
- **Email Service**: Nodemailer / SendGrid for college email verification

### Infrastructure

- **Deployment**: Vercel (frontend + API)
- **Database**: Supabase / Railway / Neon (managed PostgreSQL)
- **Redis**: Upstash (managed Redis for job queue)
- **Storage**: AWS S3 (file storage with encryption)

## Frontend Architecture

### Component Hierarchy

```mermaid
graph TD
    A[App Layout] --> B[Auth Pages]
    A --> C[Student Dashboard]
    A --> D[Admin Dashboard]

    B --> E[Login/Signup]

    C --> F[Upload Interface]
    C --> G[Verification Status]
    C --> H[Email Verification]

    D --> I[Review Queue]
    D --> J[Analytics Dashboard]
    D --> K[Audit Logs]
```

### Core Components

#### Authentication Components

- **LoginForm**: JWT-based authentication with NextAuth integration
- **SignupForm**: Student/admin role selection with form validation
- **ProtectedRoute**: Role-based access control wrapper

#### Student Interface Components

- **IDUploadForm**: Drag-and-drop file upload with validation
  - File type validation (JPG, PNG, PDF only)
  - Size limit enforcement (10MB max)
  - Preview functionality
- **VerificationStatus**: Real-time status tracking with progress indicators
- **EmailVerification**: College email OTP verification flow

#### Admin Interface Components

- **ReviewQueue**: Paginated list of pending verifications
- **ReviewModal**: Detailed ID review with OCR results and approval/rejection
- **AnalyticsDashboard**: Verification metrics and trends (Recharts)
- **AuditLog**: System activity tracking and compliance

### State Management Strategy

```typescript
// React Query for server state
const useVerificationStatus = () => {
  return useQuery({
    queryKey: ["verification-status"],
    queryFn: () => fetch("/api/student/status").then((res) => res.json()),
    refetchInterval: 5000, // Real-time updates
  });
};

// Local state for forms
const [uploadState, setUploadState] = useState({
  file: null,
  college: "",
  studentNumber: "",
  isUploading: false,
});
```

### Routing & Navigation

```
/auth/login          → Login page
/auth/signup         → Registration with role selection
/student/dashboard   → Student verification interface
/student/upload      → ID upload form
/student/status      → Verification tracking
/admin/dashboard     → Admin overview and analytics
/admin/review        → Pending verification queue
/admin/audit         → System audit logs
```

## Backend Architecture

### API Endpoints Reference

#### Authentication Endpoints

```
POST /api/auth/signup
- Body: { name, email, password, role: 'student' | 'admin' }
- Response: { user, token }
- Validation: Email uniqueness, password strength

POST /api/auth/login
- Body: { email, password }
- Response: { user, token }
- Security: Rate limiting, JWT token generation
```

#### Student Verification Endpoints

```
POST /api/student/upload
- Headers: Authorization Bearer token
- Body: FormData { file, collegeName, studentNumber }
- Response: { verificationId, status }
- Security: File type validation, virus scanning

GET /api/student/status
- Headers: Authorization Bearer token
- Response: { status, confidence, reviewNotes }
- Real-time: Polling every 5 seconds

POST /api/student/verify-email
- Body: { collegeEmail, verificationId }
- Response: { otpSent: boolean }
- Validation: College domain verification
```

#### Admin Review Endpoints

```
GET /api/admin/review?page=1&limit=20
- Headers: Authorization (admin only)
- Response: { verifications[], total, page }
- Filtering: By status, college, date range

POST /api/admin/review/:id/approve
- Headers: Authorization (admin only)
- Body: { notes? }
- Response: { success: boolean }
- Side Effects: Status update, notification email

POST /api/admin/review/:id/reject
- Headers: Authorization (admin only)
- Body: { reason, notes }
- Response: { success: boolean }
- Side Effects: Status update, cleanup job
```

### Data Models & ORM Mapping

```prisma
model User {
  id            String    @id @default(uuid())
  name          String
  email         String    @unique
  passwordHash  String
  role          Role      @default(STUDENT)
  isStudent     Boolean   @default(false)
  studentStatus StudentStatus @default(PENDING)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  studentIDs    StudentID[]
  reviewedIDs   StudentID[] @relation("ReviewedBy")
  auditLogs     AuditLog[]

  @@map("users")
}

model StudentID {
  id               String    @id @default(uuid())
  userId           String
  collegeName      String
  studentNumber    String
  uploadedPath     String
  ocrText          Json?     // OCR extraction results
  confidence       Int?      // OCR confidence score (0-100)
  status           VerificationStatus @default(PENDING)
  verificationScore Int?     // Overall verification score
  reviewerId       String?
  reviewNotes      String?
  imageHash        String    // For duplicate detection
  createdAt        DateTime  @default(now())
  updatedAt        DateTime  @updatedAt

  // Relations
  user             User      @relation(fields: [userId], references: [id])
  reviewer         User?     @relation("ReviewedBy", fields: [reviewerId], references: [id])

  @@map("student_ids")
  @@index([status])
  @@index([imageHash])
}

model AuditLog {
  id        String   @id @default(uuid())
  action    String   // UPLOAD, APPROVE, REJECT, LOGIN, etc.
  actorId   String
  targetId  String?  // StudentID or User ID
  details   Json     // Additional context
  ipAddress String?
  userAgent String?
  timestamp DateTime @default(now())

  // Relations
  actor     User     @relation(fields: [actorId], references: [id])

  @@map("audit_logs")
  @@index([timestamp])
  @@index([action])
}

enum Role {
  STUDENT
  ADMIN
}

enum StudentStatus {
  PENDING
  VERIFIED
  REJECTED
}

enum VerificationStatus {
  PENDING
  PROCESSING
  VERIFIED
  REJECTED
  EXPIRED
}
```

### Business Logic Layer

#### OCR Verification Service

```typescript
class OCRVerificationService {
  async processStudentID(filePath: string, metadata: StudentMetadata) {
    // 1. Extract text using Tesseract.js/Google Vision
    const ocrResults = await this.extractText(filePath);

    // 2. Parse structured data (name, college, ID number)
    const parsedData = await this.parseStructuredData(ocrResults);

    // 3. Calculate confidence score
    const confidence = this.calculateConfidence(parsedData, metadata);

    // 4. Auto-approve if confidence > 85%
    if (confidence >= 85) {
      return { status: "VERIFIED", confidence, autoApproved: true };
    }

    // 5. Queue for manual review
    await this.queueForReview(parsedData, confidence);
    return { status: "PENDING", confidence, autoApproved: false };
  }
}
```

#### Fraud Prevention Service

```typescript
class FraudPreventionService {
  async checkDuplicateID(imageHash: string): Promise<boolean> {
    const existing = await prisma.studentID.findFirst({
      where: { imageHash, status: "VERIFIED" },
    });
    return !!existing;
  }

  async validateCollegeEmail(
    email: string,
    collegeName: string
  ): Promise<boolean> {
    const domain = email.split("@")[1];
    const knownDomains = await this.getCollegeDomains(collegeName);
    return knownDomains.includes(domain);
  }
}
```

#### File Management Service

```typescript
class FileManagementService {
  async uploadFile(file: File, userId: string): Promise<string> {
    // 1. Validate file type and size
    this.validateFile(file);

    // 2. Generate secure filename
    const filename = `${userId}/${Date.now()}-${crypto.randomUUID()}.${
      file.ext
    }`;

    // 3. Encrypt and upload to S3
    const encryptedFile = await this.encryptFile(file);
    const uploadResult = await s3
      .upload({
        Bucket: process.env.S3_BUCKET,
        Key: filename,
        Body: encryptedFile,
        ServerSideEncryption: "AES256",
      })
      .promise();

    return uploadResult.Location;
  }

  async scheduleCleanup(
    filePath: string,
    delay: number = 6 * 30 * 24 * 60 * 60 * 1000
  ) {
    // Schedule file deletion after 6 months
    await queue.add("cleanup-file", { filePath }, { delay });
  }
}
```

### Background Job Processing

```typescript
// BullMQ job processors
const verificationQueue = new Queue("verification-processing");

verificationQueue.process("ocr-extract", async (job) => {
  const { studentIdRecord } = job.data;

  try {
    // Process OCR in background
    const results = await ocrService.processStudentID(
      studentIdRecord.uploadedPath,
      { collegeName: studentIdRecord.collegeName }
    );

    // Update database with results
    await prisma.studentID.update({
      where: { id: studentIdRecord.id },
      data: {
        ocrText: results.extractedData,
        confidence: results.confidence,
        status: results.autoApproved ? "VERIFIED" : "PENDING",
      },
    });

    // Send notification email
    if (results.autoApproved) {
      await emailService.sendApprovalNotification(studentIdRecord.userId);
    }
  } catch (error) {
    // Handle OCR failures
    await prisma.studentID.update({
      where: { id: studentIdRecord.id },
      data: { status: "REJECTED", reviewNotes: "OCR processing failed" },
    });
  }
});
```

## Data Flow Between Layers

### Student Verification Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant F as Frontend
    participant A as API
    participant OCR as OCR Service
    participant Q as Job Queue
    participant DB as Database

    S->>F: Upload ID + details
    F->>A: POST /api/student/upload
    A->>DB: Create StudentID record
    A->>Q: Queue OCR job
    A->>F: Return verification ID

    Q->>OCR: Process image
    OCR->>DB: Update with results

    alt Auto-approved (confidence > 85%)
        OCR->>DB: Set status = VERIFIED
        OCR->>S: Send approval email
    else Manual review needed
        OCR->>DB: Set status = PENDING
        Note over A: Admin reviews in dashboard
    end

    F->>A: Poll /api/student/status
    A->>F: Return current status
```

### Admin Review Flow

```mermaid
sequenceDiagram
    participant A as Admin
    participant F as Frontend
    participant API as API
    participant DB as Database
    participant Email as Email Service

    A->>F: Access review dashboard
    F->>API: GET /api/admin/review
    API->>DB: Fetch pending verifications
    DB->>F: Return verification list

    A->>F: Review specific ID
    F->>API: GET /api/admin/review/:id
    API->>F: Return detailed verification data

    alt Approve verification
        A->>F: Click approve
        F->>API: POST /api/admin/review/:id/approve
        API->>DB: Update status to VERIFIED
        API->>Email: Send approval notification
    else Reject verification
        A->>F: Click reject + reason
        F->>API: POST /api/admin/review/:id/reject
        API->>DB: Update status to REJECTED
        API->>Email: Send rejection notification
    end
```

## Security & Privacy Architecture

### File Security

```typescript
// File encryption before storage
const encryptFile = (buffer: Buffer): Buffer => {
  const cipher = crypto.createCipher("aes-256-gcm", process.env.ENCRYPTION_KEY);
  return Buffer.concat([cipher.update(buffer), cipher.final()]);
};

// Secure file access with time-limited URLs
const generateSignedUrl = (filePath: string, expiresIn: number = 3600) => {
  return s3.getSignedUrl("getObject", {
    Bucket: process.env.S3_BUCKET,
    Key: filePath,
    Expires: expiresIn,
  });
};
```

### Authentication & Authorization

```typescript
// JWT middleware with role-based access
const authMiddleware = (allowedRoles: Role[]) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    const token = req.headers.authorization?.replace("Bearer ", "");

    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET) as JWTPayload;
      const user = await prisma.user.findUnique({
        where: { id: decoded.userId },
      });

      if (!user || !allowedRoles.includes(user.role)) {
        return res.status(403).json({ error: "Insufficient permissions" });
      }

      req.user = user;
      next();
    } catch (error) {
      return res.status(401).json({ error: "Invalid token" });
    }
  };
};
```

### Privacy Compliance

- **Data Retention**: Student ID files auto-deleted 6 months after account deletion
- **Encryption**: All uploaded files encrypted at rest (AES-256)
- **Access Logging**: All file access and admin actions logged for audit
- **Minimal Data**: Only necessary ID information extracted and stored

## Testing Strategy

### Unit Testing

```typescript
// OCR Service tests
describe("OCRVerificationService", () => {
  test("should extract college name from ID", async () => {
    const mockImage = "path/to/test-id.jpg";
    const result = await ocrService.extractText(mockImage);
    expect(result.collegeName).toBe("Test University");
  });

  test("should calculate confidence score correctly", () => {
    const ocrData = { collegeName: "MIT", studentId: "12345" };
    const inputData = { collegeName: "MIT", studentNumber: "12345" };
    const confidence = ocrService.calculateConfidence(ocrData, inputData);
    expect(confidence).toBeGreaterThan(90);
  });
});
```

### Integration Testing

```typescript
// API endpoint tests
describe("Student Upload API", () => {
  test("should upload and process student ID", async () => {
    const response = await request(app)
      .post("/api/student/upload")
      .set("Authorization", `Bearer ${studentToken}`)
      .attach("file", "test/fixtures/student-id.jpg")
      .field("collegeName", "Test University")
      .field("studentNumber", "12345");

    expect(response.status).toBe(200);
    expect(response.body.verificationId).toBeDefined();
  });
});
```

### End-to-End Testing

- **Cypress**: Full user journey from signup to verification approval
- **Test Scenarios**:
  - Student registration and ID upload
  - OCR processing and auto-approval
  - Manual admin review workflow
  - Email verification flow
