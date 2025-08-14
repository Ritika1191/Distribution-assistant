# Design Document - Distribution Assistant

## Overview

The Distribution Assistant is a React-based web application that provides a multi-step workflow for research participant recruitment. The system integrates with Rival platform APIs to fetch participant data, analyze distributions, and generate targeted recruitment lists using AI-powered criteria interpretation.

### Key Design Principles
- **Progressive Disclosure**: Multi-step interface revealing complexity incrementally
- **AI-Assisted Input**: Natural language processing for demographic criteria
- **Data Integrity**: Robust validation and error handling throughout the workflow
- **Responsive Design**: Optimized for desktop research environments
- **Session Persistence**: Maintain user progress across workflow steps

## Architecture

### High-Level Architecture

```mermaid
graph TB
    A[React Frontend] --> B[State Management Layer]
    B --> C[API Service Layer]
    C --> D[Rival API Integration]
    C --> E[AI Processing Service]
    
    F[Session Storage] --> B
    G[CSV Export Service] --> A
    
    subgraph "External Services"
        D
        H[Claude AI API]
    end
    
    E --> H
```

### Technology Stack
- **Frontend**: React 18+ with TypeScript
- **State Management**: React Context + useReducer for workflow state
- **HTTP Client**: Axios for API communications
- **UI Components**: Material-UI or similar component library
- **Data Visualization**: Recharts or D3.js for distribution charts
- **File Export**: Papa Parse for CSV generation
- **AI Integration**: Anthropic Claude API for criteria processing

### Component Architecture

```mermaid
graph TD
    A[App] --> B[WorkflowProvider]
    B --> C[StepContainer]
    
    C --> D[Step1: DomainSelection]
    C --> E[Step2: ChatSelection] 
    C --> F[Step3: DistributionAnalysis]
    C --> G[Step4: InputModeSelection]
    C --> H[Step5: TargetCriteria]
    C --> I[Step6: AIProcessing]
    C --> J[Step7: Results]
    
    K[APIService] --> L[RivalAPIClient]
    K --> M[AIProcessingClient]
    
    N[ExportService] --> O[CSVGenerator]
    N --> P[TableFormatter]
```

## Components and Interfaces

### Core State Management

```typescript
interface WorkflowState {
  currentStep: number;
  selectedDomain: ResearchDomain | null;
  selectedChat: Chat | null;
  distributionData: DistributionData | null;
  processingMode: 'fill-gaps' | 'fresh-recruitment';
  targetCriteria: TargetCriteria;
  processedResults: ProcessedResults | null;
  errors: Record<string, string[]>;
}

interface TargetCriteria {
  targetCompletes: string | DemographicTable;
  additionalConditions: string;
  incidenceRate: number; // Default: 100
  loiCompletionRate: number; // Default: 100
  chatExclusion?: {
    operator: 'exclude' | 'invite-only';
    chats: string[];
    statuses: ParticipantStatus[];
  };
}
```

### API Integration Interfaces

```typescript
interface RivalAPIClient {
  getResearchDomains(): Promise<ResearchDomain[]>;
  getChatsByDomain(domainId: string): Promise<Chat[]>;
  getDistributionData(chatId: string): Promise<DistributionData>;
  getParticipants(query: StructuredQuery): Promise<Participant[]>;
  getProfileAttributes(domainId: string): Promise<ProfileAttribute[]>;
}

interface AIProcessingClient {
  interpretCriteria(
    criteria: string, 
    availableAttributes: ProfileAttribute[]
  ): Promise<StructuredQuery>;
  validateCriteria(
    criteria: string,
    attributes: ProfileAttribute[]
  ): Promise<ValidationResult>;
}
```

### Step Components

#### Step 1: Domain Selection
- Simple selection interface displaying two research domains
- Persistent selection with visual confirmation
- Error handling for API failures

#### Step 2: Chat Selection
- Paginated list of available chats with search functionality
- Display chat metadata (name, creation date, status)
- Loading states during API calls

#### Step 3: Distribution Analysis
- Visual charts showing current participant distribution
- Summary metrics with color-coded status indicators
- Responsive table layout for detailed breakdowns

#### Step 4: Input Mode Selection
- Clear explanation of each mode with examples
- Visual indicators showing difference between modes
- Mode selection affects subsequent calculation displays

#### Step 5: Target Criteria Input
- Dynamic form supporting both text and table input modes
- Rich text editor for additional conditions
- Numeric inputs with validation for rates
- Chat exclusion interface with multi-select capabilities

#### Step 6: AI Processing & Validation
- Real-time criteria interpretation feedback
- Validation error display with suggested corrections
- Loading states during AI processing
- Confirmation step before query execution

#### Step 7: Results Display
- Participant list with export functionality
- Demographic breakdown matching input format
- Warning messages for insufficient participants
- Statistics summary with projections

## Data Models

### Core Entities

```typescript
interface ResearchDomain {
  id: string;
  name: string; // "ARG US Panel" | "ARG Canada Panel"
  status: 'active' | 'inactive';
}

interface Chat {
  id: string;
  name: string;
  domainId: string;
  createdAt: Date;
  status: 'active' | 'paused' | 'completed';
}

interface Participant {
  id: string;
  lastState: ParticipantStatus;
  changedAt: Date;
  groupResponseRate: number;
  profileAttributes: Record<string, any>;
}

type ParticipantStatus = 
  | 'delivered' | 'entered' | 'incomplete' 
  | 'completed' | 'disqualified' | 'over-quota' 
  | 'failed' | 'cancelled';

interface DemographicTable {
  structure: TableStructure;
  data: TableCell[][];
}

interface TableCell {
  targetCount: number;
  responseRate?: number;
  incidenceRate: number;
  inviteCount: number;
  completedCount?: number;
}
```

### Processing Models

```typescript
interface StructuredQuery {
  conditions: QueryCondition[];
  exclusions: ParticipantExclusion[];
  sampleSize: number;
  randomSeed?: string;
}

interface ValidationResult {
  isValid: boolean;
  errors: ValidationError[];
  suggestions: string[];
  interpretedQuery: StructuredQuery;
}

interface ProcessedResults {
  participantIds: string[];
  demographics: DemographicBreakdown;
  statistics: ResultStatistics;
  warnings: string[];
}
```

## Error Handling

### Error Categories
1. **Network Errors**: API connectivity issues
2. **Validation Errors**: Invalid input data or criteria
3. **Processing Errors**: AI interpretation failures
4. **Data Errors**: Insufficient participants or missing attributes

### Error Handling Strategy
- **User-Friendly Messages**: Convert technical errors to actionable feedback
- **Retry Mechanisms**: Automatic retry for transient network failures
- **Graceful Degradation**: Allow progression with warnings when possible
- **Error Recovery**: Clear paths to resolve validation issues

### Error UI Components
```typescript
interface ErrorBoundary {
  fallback: React.ComponentType<{error: Error}>;
  onError: (error: Error, errorInfo: ErrorInfo) => void;
}

interface ValidationErrorDisplay {
  errors: ValidationError[];
  suggestions: string[];
  onRetry: () => void;
}
```

## Testing Strategy

### Unit Testing
- **Component Testing**: React Testing Library for all UI components
- **Service Testing**: Mock API responses and test data transformations
- **Utility Testing**: Pure functions for calculations and data processing
- **Hook Testing**: Custom hooks for state management and API calls

### Integration Testing
- **API Integration**: Test with mock Rival API responses
- **Workflow Testing**: End-to-end step progression
- **Error Scenarios**: Network failures and invalid data handling

### E2E Testing
- **Happy Path**: Complete workflow from domain selection to export
- **Error Paths**: Invalid inputs and API failures
- **Browser Compatibility**: Chrome, Firefox, Safari testing

### Performance Testing
- **Large Datasets**: Test with realistic participant volumes
- **AI Processing**: Response time benchmarks for criteria interpretation
- **Memory Usage**: Monitor for memory leaks in long sessions

### Test Data Strategy
- **Mock Data**: Realistic participant datasets for development
- **API Mocking**: Comprehensive Rival API response mocking
- **Error Simulation**: Controlled error injection for testing

## Security Considerations

### Data Protection
- **API Keys**: Secure storage of Rival API credentials
- **Session Data**: Encrypt sensitive participant information
- **Export Security**: Sanitize exported data for PII protection

### Access Control
- **Authentication**: Integration with existing auth systems
- **Authorization**: Role-based access to different research domains
- **Audit Logging**: Track user actions for compliance

### Input Validation
- **Sanitization**: Clean all user inputs before processing
- **XSS Prevention**: Proper escaping of dynamic content
- **CSRF Protection**: Token-based request validation