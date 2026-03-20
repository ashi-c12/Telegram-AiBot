# AI-Powered Digital Personal Assistant for Government Officers

## 🎯 Project Overview

An AI-powered mobile assistant for government officers that automates scheduling, document handling, and communication to enhance productivity and governance efficiency for the Real Time Governance Society (RTGS), Government of Andhra Pradesh.

## 🚀 Key Features

### 🤖 AI-Powered Core Features
- **Smart Calendar Management**: AI conflict detection, auto-rescheduling, meeting optimization
- **Instruction Processing**: WhatsApp message analysis, task extraction, priority assignment
- **Document Intelligence**: AI content analysis, auto-routing, key insights extraction
- **Secure Communication**: Encrypted messaging, VoIP calls, video conferencing
- **Citizen Engagement**: Solution proposal evaluation, e-appointment scheduling

### 🔧 Technical Features
- **Multi-language Support**: English and Telugu processing
- **Vector Search**: Semantic document and instruction search
- **Real-time Notifications**: Push, email, SMS notifications
- **Audit Logging**: Complete DPDP compliance tracking
- **Mobile-First API**: RESTful API for mobile app integration

## 📋 System Requirements

- Python 3.8+
- MongoDB 4.4+
- 4GB RAM minimum
- 10GB storage space

## 🛠️ Installation & Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd ai-ass
```

### 2. Install Dependencies
```bash
pip install -r requirements_updated.txt
```

### 3. Setup Environment
```bash
cp .env.example .env
# Edit .env with your configuration
```

### 4. Start MongoDB
```bash
# Windows
net start MongoDB

# Linux/Mac
sudo systemctl start mongod
```

### 5. Initialize & Start Application
```bash
python startup.py
```

## 🔑 Sample Login Credentials

| Role | Employee ID | Password | Department |
|------|-------------|----------|------------|
| Senior Officer | RTGS001 | password123 | RTGS |
| Officer | RTGS002 | password123 | RTGS |
| Admin | ADMIN001 | password123 | IT |

## 📚 API Documentation

### Base URL: `http://localhost:8000`

### 🔐 Authentication Endpoints

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "employee_id": "RTGS001",
  "password": "password123",
  "department": "RTGS"
}
```

#### Refresh Token
```http
POST /auth/refresh
Content-Type: application/json

{
  "refresh_token": "your_refresh_token"
}
```

### 📊 Dashboard
```http
GET /dashboard
Authorization: Bearer <access_token>
```

### 📅 Calendar Management

#### Create Meeting
```http
POST /calendar/meetings
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "title": "CMO Review Meeting",
  "description": "Monthly review with Chief Minister's Office",
  "attendees": ["user_id_1", "user_id_2"],
  "start_time": "2024-01-15T10:00:00Z",
  "end_time": "2024-01-15T11:30:00Z",
  "location": "CMO Conference Room",
  "meeting_type": "CMO",
  "priority": "high"
}
```

#### Get Meetings
```http
GET /calendar/meetings?date=2024-01-15
Authorization: Bearer <access_token>
```

#### Detect Conflicts
```http
GET /calendar/conflicts
Authorization: Bearer <access_token>
```

### 📝 Task Management

#### Create Task
```http
POST /tasks
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "title": "Prepare quarterly report",
  "description": "Digital governance initiatives report",
  "due_date": "2024-01-19T17:00:00Z",
  "priority": "high"
}
```

#### Process WhatsApp Instruction
```http
POST /instructions/process
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "content": "Please prepare the quarterly report by Friday",
  "source": "whatsapp",
  "from_user": "user_id"
}
```

### 📄 Document Intelligence

#### Upload Document
```http
POST /documents/upload
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "filename": "policy_draft.pdf",
  "file_content": "base64_encoded_content",
  "file_type": "pdf",
  "department": "RTGS"
}
```

#### Route Document
```http
POST /documents/{document_id}/route
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "to_department": "Legal",
  "action": "review_required",
  "notes": "Urgent policy review needed"
}
```

### 💬 Communication

#### Send Secure Message
```http
POST /communication/messages
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "to_user_id": "recipient_user_id",
  "content": "Confidential message content",
  "message_type": "text"
}
```

#### Initiate Call
```http
POST /communication/calls/initiate
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "to_user_id": "recipient_user_id",
  "call_type": "voice"
}
```

### 🏛️ Citizen Engagement

#### Get Problem Statements
```http
GET /citizen/problems
```

#### Submit Solution
```http
POST /citizen/solutions
Content-Type: application/json

{
  "problem_statement_id": "problem_id",
  "proposer_name": "TechStart Solutions",
  "proposer_email": "contact@techstart.com",
  "proposer_type": "startup",
  "solution_title": "AI Grievance Classifier",
  "solution_description": "Machine learning model to categorize grievances"
}
```

#### Request Appointment
```http
POST /citizen/appointments
Content-Type: application/json

{
  "requester_name": "Rajesh Kumar",
  "requester_email": "rajesh@innovateap.com",
  "requester_type": "startup",
  "purpose": "Discuss AI solution for traffic management",
  "preferred_dates": ["2024-01-20T10:00:00Z", "2024-01-21T14:00:00Z"]
}
```

### 📱 WhatsApp Integration

#### Webhook (for WhatsApp Business API)
```http
POST /whatsapp/webhook
Content-Type: application/json

{
  "from_number": "+919876543210",
  "message": "Schedule meeting with district collector tomorrow",
  "timestamp": "2024-01-15T10:00:00Z",
  "message_type": "text"
}
```

### 🤖 AI Features

#### Chat with AI Assistant
```http
POST /ai/chat
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "message": "What are my pending tasks for today?",
  "language": "english"
}
```

#### Get AI Insights
```http
GET /ai/insights
Authorization: Bearer <access_token>
```

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile App    │    │  Citizen Portal │    │ WhatsApp API    │
│   (React/Flutter)│    │   (Web App)     │    │   Integration   │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼───────────────┐
                    │      FastAPI Gateway       │
                    │   (Authentication & APIs)   │
                    └─────────────┬───────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                       │                        │
┌───────▼────────┐    ┌─────────▼─────────┐    ┌─────────▼─────────┐
│  AI Processing │    │   Core Services   │    │   External APIs   │
│   • NLP/ML     │    │  • Calendar       │    │  • Zoom/Teams     │
│   • Embeddings │    │  • Tasks          │    │  • Email/SMS      │
│   • Intent     │    │  • Documents      │    │  • WhatsApp       │
│   • Entities   │    │  • Communication  │    │  • Government     │
└────────────────┘    └───────────────────┘    └───────────────────┘
                                 │
                    ┌─────────────▼───────────────┐
                    │      MongoDB Database       │
                    │  • Collections & Indexes    │
                    │  • Vector Search            │
                    │  • Audit Logs              │
                    └─────────────────────────────┘
```

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Message Encryption**: End-to-end encrypted communications
- **DPDP Compliance**: Data protection and privacy compliance
- **Audit Logging**: Complete activity tracking
- **Role-based Access**: Granular permission system

## 📊 AI Capabilities

### Natural Language Processing
- **Intent Classification**: Meeting, task, document, urgent request detection
- **Entity Extraction**: Names, dates, locations, organizations
- **Language Detection**: English/Telugu support
- **Priority Analysis**: Automatic urgency level assignment

### Machine Learning Features
- **Document Analysis**: Key points, action suggestions, routing
- **Meeting Optimization**: Conflict detection, alternative suggestions
- **Task Prioritization**: AI-driven priority assignment
- **Solution Evaluation**: Citizen proposal scoring

### Vector Search
- **Semantic Search**: Find similar documents and instructions
- **Content Matching**: Relevance-based retrieval
- **Contextual Understanding**: Meaning-based search results

## 🌐 Integration Points

### External Services
- **WhatsApp Business API**: Message processing and responses
- **Zoom/Teams API**: Video conferencing integration
- **Email/SMS Services**: Multi-channel notifications
- **Government Systems**: Data synchronization

### Mobile App Integration
- **RESTful APIs**: Complete mobile app support
- **Real-time Updates**: WebSocket notifications
- **Offline Support**: Local data caching
- **Push Notifications**: Cross-platform alerts

## 📈 Performance Metrics

### AI Accuracy Targets
- **Intent Classification**: >85% accuracy
- **Entity Extraction**: >80% accuracy
- **Document Analysis**: >90% relevance
- **Meeting Optimization**: >95% conflict detection

### System Performance
- **API Response Time**: <200ms average
- **Database Queries**: <100ms average
- **File Upload**: <5s for 10MB files
- **Concurrent Users**: 1000+ supported

## 🚀 Deployment

### Production Setup
1. **Environment Configuration**
   ```bash
   # Set production environment variables
   export MONGODB_URL="mongodb://prod-server:27017/"
   export JWT_SECRET_KEY="secure-production-key"
   export DEBUG=False
   ```

2. **Database Setup**
   ```bash
   # Create production database
   # Setup replica sets for high availability
   # Configure backup strategies
   ```

3. **Application Deployment**
   ```bash
   # Using Docker
   docker build -t ai-assistant .
   docker run -p 8000:8000 ai-assistant
   
   # Using systemd service
   sudo systemctl enable ai-assistant
   sudo systemctl start ai-assistant
   ```

## 🧪 Testing

### Run Tests
```bash
pytest tests/ -v
```

### API Testing
```bash
# Test authentication
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"employee_id":"RTGS001","password":"password123","department":"RTGS"}'

# Test dashboard
curl -X GET http://localhost:8000/dashboard \
  -H "Authorization: Bearer <access_token>"
```

## 📞 Support & Contact

- **Technical Support**: tech-support@rtgs.gov.in
- **Documentation**: [API Docs](http://localhost:8000/docs)
- **Health Check**: [System Status](http://localhost:8000/health)

## 📄 License

Government of Andhra Pradesh - Real Time Governance Society (RTGS)
Restricted Use - Government Officials Only

---

**🎯 Built for RTGS Hackathon - AI for Productivity and Governance Efficiency**