# Design Document: CodeMore VS Code Extension

## Overview

CodeMore is a VS Code extension that provides comprehensive code quality analysis through a sophisticated three-tier architecture. The system consists of three main components:

1. **Extension Host** - TypeScript-based VS Code extension that handles UI integration and user interactions
2. **Context Daemon** - Background Node.js service that performs all analysis operations
3. **Webview Dashboard** - React-based UI for visualizing analysis results

The analysis pipeline processes code through three sequential stages:
- **External Tools** (Biome, Ruff, TFLint, Semgrep, Checkov)
- **Static Analysis** (TypeScript AST-based analysis)
- **AI Analysis** (Optional, on-demand only)

Communication between components uses JSON-RPC for Extension Host ↔ Context Daemon and message passing for Extension Host ↔ Webview Dashboard.

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                        VS Code Process                       │
│  ┌────────────────────┐         ┌─────────────────────────┐ │
│  │  Extension Host    │◄───────►│  Webview Dashboard      │ │
│  │  (TypeScript)      │ Message │  (React)                │ │
│  │                    │ Passing │                         │ │
│  └─────────┬──────────┘         └─────────────────────────┘ │
│            │ JSON-RPC                                        │
└────────────┼─────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Context Daemon Process                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Analysis Pipeline                        │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │   │
│  │  │ External │─►│  Static  │─►│   AI Analyzer    │   │   │
│  │  │ Analyzer │  │ Analyzer │  │   (Optional)     │   │   │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Analysis Queue                           │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │  │ Pending │─►│Progress │─►│Complete │             │   │
│  │  └─────────┘  └─────────┘  └─────────┘             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              File Watcher (Chokidar)                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Three-Tier Analysis Pipeline

The analysis pipeline processes code through three sequential stages:

**Stage 1: External Tools**
- Executes third-party analysis tools as child processes
- Supported tools: Biome (JS/TS), Ruff (Python), TFLint (Terraform), Semgrep (multi-language), Checkov (IaC)
- Each tool outputs issues in its native format
- Results are normalized to a common Issue format
- Failures in one tool do not block subsequent tools

**Stage 2: Static Analysis**
- Uses TypeScript Compiler API to parse source files into AST
- Implements custom analysis rules for TypeScript/JavaScript
- Detects patterns: unused variables, complexity issues, best practice violations
- Operates on AST nodes without executing code
- Caches parsed ASTs for performance

**Stage 3: AI Analysis (Optional)**
- Only triggered on explicit user request for specific issues
- Sends issue context + related files to configured LLM provider
- Generates fix suggestions with confidence scores
- Returns diff preview for user approval
- Never runs automatically during file save or workspace analysis

### Communication Protocols

**JSON-RPC (Extension Host ↔ Context Daemon)**
- Request/Response pattern for analysis operations
- Methods: `analyze_file`, `analyze_workspace`, `get_results`, `generate_fix`
- Bidirectional: Extension can request analysis, Daemon can push progress updates
- Error handling: timeout, retry with exponential backoff, automatic daemon restart

**Message Passing (Extension Host ↔ Webview Dashboard)**
- Unidirectional: Extension sends data to Webview
- Message types: `update_results`, `update_progress`, `update_config`
- Webview sends commands back via `postMessage` API
- State synchronization: Webview requests full state on mount

## Components and Interfaces

### Extension Host

**Responsibilities:**
- VS Code API integration (commands, configuration, webviews)
- Lifecycle management (activation, deactivation)
- Context Daemon process management (start, stop, restart)
- JSON-RPC client for daemon communication
- Webview panel creation and message routing
- File system event monitoring coordination

**Key Interfaces:**

```typescript
interface ExtensionHost {
  activate(context: vscode.ExtensionContext): Promise<void>
  deactivate(): Promise<void>
  startDaemon(): Promise<void>
  stopDaemon(): Promise<void>
  sendAnalysisRequest(request: AnalysisRequest): Promise<AnalysisResult>
  openDashboard(): void
  handleConfigChange(config: Configuration): void
}

interface AnalysisRequest {
  type: 'file' | 'workspace'
  files: string[]
  options: AnalysisOptions
}

interface AnalysisOptions {
  useExternalTools: boolean
  useStaticAnalysis: boolean
  useAI: boolean
  excludePatterns: string[]
}
```

### Context Daemon

**Responsibilities:**
- Background analysis execution
- Analysis queue management
- File watching and change detection
- Result caching and persistence
- External tool process management
- JSON-RPC server for extension communication

**Key Interfaces:**

```typescript
interface ContextDaemon {
  start(): Promise<void>
  stop(): Promise<void>
  handleAnalysisRequest(request: AnalysisRequest): Promise<AnalysisResult>
  handleFixRequest(request: FixRequest): Promise<FixSuggestion>
  watchFiles(patterns: string[]): void
  unwatchFiles(): void
}

interface AnalysisQueue {
  enqueue(task: AnalysisTask): void
  dequeue(): AnalysisTask | null
  cancel(taskId: string): void
  getProgress(): QueueProgress
}

interface AnalysisTask {
  id: string
  type: 'file' | 'workspace'
  files: string[]
  status: 'pending' | 'in-progress' | 'completed' | 'failed'
  priority: number
  createdAt: Date
}
```

### External Analyzer

**Responsibilities:**
- Execute external analysis tools as child processes
- Parse tool-specific output formats
- Normalize results to common Issue format
- Handle tool failures gracefully
- Manage tool configuration

**Key Interfaces:**

```typescript
interface ExternalAnalyzer {
  analyze(file: string, tool: AnalysisTool): Promise<Issue[]>
  isToolAvailable(tool: AnalysisTool): Promise<boolean>
  getToolVersion(tool: AnalysisTool): Promise<string>
}

type AnalysisTool = 'biome' | 'ruff' | 'tflint' | 'semgrep' | 'checkov'

interface ToolConfig {
  tool: AnalysisTool
  executable: string
  args: string[]
  filePatterns: string[]
}
```

### Static Analyzer

**Responsibilities:**
- Parse source files using TypeScript Compiler API
- Traverse AST to detect code quality issues
- Implement custom analysis rules
- Cache parsed ASTs for performance
- Support multiple file types

**Key Interfaces:**

```typescript
interface StaticAnalyzer {
  analyze(file: string, content: string): Promise<Issue[]>
  parseFile(file: string, content: string): SourceFile
  visitNode(node: Node, rules: AnalysisRule[]): Issue[]
}

interface AnalysisRule {
  name: string
  category: IssueCategory
  severity: IssueSeverity
  check(node: Node, context: AnalysisContext): Issue | null
}

interface AnalysisContext {
  sourceFile: SourceFile
  typeChecker: TypeChecker
  options: CompilerOptions
}
```

### AI Analyzer

**Responsibilities:**
- Generate fix suggestions for specific issues
- Communicate with LLM providers (OpenAI, Anthropic, Gemini, local)
- Build context from issue location and related files
- Parse LLM responses into structured suggestions
- Calculate confidence scores

**Key Interfaces:**

```typescript
interface AIAnalyzer {
  generateFix(issue: Issue, context: CodeContext): Promise<FixSuggestion>
  buildContext(issue: Issue): Promise<CodeContext>
  selectProvider(): LLMProvider
}

interface LLMProvider {
  name: 'openai' | 'anthropic' | 'gemini' | 'local'
  apiKey?: string
  endpoint?: string
  model: string
}

interface CodeContext {
  issueFile: string
  issueContent: string
  issueLocation: Location
  relatedFiles: Map<string, string>
  projectStructure: string[]
}

interface FixSuggestion {
  issue: Issue
  description: string
  diff: string
  confidence: number
  reasoning: string
}
```

### Webview Dashboard

**Responsibilities:**
- Display analysis results and metrics
- Render charts and visualizations
- Handle user interactions (filter, sort, navigate)
- Request AI fix suggestions
- Apply approved fixes

**Key Interfaces:**

```typescript
interface WebviewDashboard {
  render(state: DashboardState): void
  handleMessage(message: DashboardMessage): void
  requestFix(issue: Issue): void
  applyFix(suggestion: FixSuggestion): void
}

interface DashboardState {
  healthScore: number
  issuesBySeverity: Map<IssueSeverity, number>
  issuesByCategory: Map<IssueCategory, number>
  technicalDebt: TechnicalDebt
  fileTypeBreakdown: Map<string, number>
  topIssues: Issue[]
  analysisProgress: AnalysisProgress
}

interface DashboardMessage {
  type: 'update_results' | 'update_progress' | 'request_fix' | 'apply_fix'
  payload: any
}
```

### File Watcher

**Responsibilities:**
- Monitor workspace files for changes using Chokidar
- Debounce rapid file changes
- Filter changes based on exclusion patterns
- Trigger incremental analysis
- Handle file rename and delete events

**Key Interfaces:**

```typescript
interface FileWatcher {
  watch(patterns: string[], excludePatterns: string[]): void
  unwatch(): void
  onFileChange(callback: (file: string, event: FileEvent) => void): void
}

type FileEvent = 'add' | 'change' | 'unlink' | 'rename'

interface FileChange {
  file: string
  event: FileEvent
  timestamp: Date
  contentHash: string
}
```

## Data Models

### Issue

Represents a detected code quality problem.

```typescript
interface Issue {
  id: string
  file: string
  location: Location
  severity: IssueSeverity
  category: IssueCategory
  message: string
  rule: string
  source: IssueSource
  suggestedFix?: string
  metadata: IssueMetadata
}

interface Location {
  startLine: number
  startColumn: number
  endLine: number
  endColumn: number
}

type IssueSeverity = 'BLOCKER' | 'CRITICAL' | 'MAJOR' | 'MINOR' | 'INFO'

type IssueCategory = 
  | 'bug'
  | 'code-smell'
  | 'performance'
  | 'security'
  | 'maintainability'
  | 'typescript-best-practices'
  | 'accessibility'

type IssueSource = 'biome' | 'ruff' | 'tflint' | 'semgrep' | 'checkov' | 'static' | 'ai'

interface IssueMetadata {
  detectedAt: Date
  tool: string
  ruleUrl?: string
  codeSnippet: string
}
```

### Analysis Result

Aggregated results from analysis operations.

```typescript
interface AnalysisResult {
  id: string
  type: 'file' | 'workspace'
  files: string[]
  issues: Issue[]
  healthScore: number
  technicalDebt: TechnicalDebt
  statistics: AnalysisStatistics
  startedAt: Date
  completedAt: Date
  duration: number
}

interface TechnicalDebt {
  estimatedHours: number
  estimatedDays: number
  breakdown: Map<IssueSeverity, number>
}

interface AnalysisStatistics {
  filesAnalyzed: number
  issuesFound: number
  issuesBySeverity: Map<IssueSeverity, number>
  issuesByCategory: Map<IssueCategory, number>
  issuesByFileType: Map<string, number>
  toolsUsed: string[]
}
```

### Configuration

User-configurable settings for the extension.

```typescript
interface Configuration {
  analysisMode: 'both' | 'external-only' | 'internal-only'
  autoAnalyze: boolean
  excludePatterns: string[]
  externalTools: ToolConfig[]
  aiProvider: LLMProvider | null
  logLevel: 'error' | 'warn' | 'info' | 'debug'
  maxConcurrentAnalysis: number
  cacheResults: boolean
}
```

### Queue Progress

Tracks progress of analysis queue operations.

```typescript
interface QueueProgress {
  totalTasks: number
  completedTasks: number
  failedTasks: number
  currentTask: AnalysisTask | null
  estimatedTimeRemaining: number
}

interface AnalysisProgress {
  phase: 'external' | 'static' | 'ai' | 'complete'
  currentFile: string
  filesProcessed: number
  totalFiles: number
  percentComplete: number
}
```

### Health Score Calculation

The health score is calculated using a weighted formula:

```typescript
interface HealthScoreCalculation {
  baseScore: 100
  blockerPenalty: number  // -20 per blocker
  criticalPenalty: number // -10 per critical
  majorPenalty: number    // -5 per major
  minorPenalty: number    // -2 per minor
  infoPenalty: number     // -0.5 per info
  minimumScore: 0
  maximumScore: 100
}

function calculateHealthScore(issues: Issue[]): number {
  let score = 100
  
  for (const issue of issues) {
    switch (issue.severity) {
      case 'BLOCKER': score -= 20; break
      case 'CRITICAL': score -= 10; break
      case 'MAJOR': score -= 5; break
      case 'MINOR': score -= 2; break
      case 'INFO': score -= 0.5; break
    }
  }
  
  return Math.max(0, Math.min(100, score))
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Analysis Pipeline Execution Order

*For any* analysis request, the Analysis_Pipeline should execute external tools first, then static analysis, then optional AI analysis (if enabled), maintaining this order regardless of individual tool failures.

**Validates: Requirements 1.1**

### Property 2: Valid TypeScript/JavaScript Parsing

*For any* valid TypeScript or JavaScript file, the Static_Analyzer should successfully parse it using the TypeScript compiler API without throwing exceptions.

**Validates: Requirements 1.3**

### Property 3: Graceful Tool Degradation

*For any* analysis request where one or more external tools are unavailable, the Analysis_Pipeline should continue with remaining tools and static analysis without failing the entire analysis operation.

**Validates: Requirements 1.5**

### Property 4: Issue Deduplication

*For any* set of issues detected by multiple tools, if two or more issues have the same file location and similar descriptions, the system should deduplicate them to a single unique issue.

**Validates: Requirements 1.7**

### Property 5: File Save Triggers Analysis

*For any* file save event in the workspace, when auto-analyze is enabled, the Extension_Host should trigger analysis for that specific file.

**Validates: Requirements 2.1, 2.2**

### Property 6: Auto-Analyze Respects Configuration

*For any* file save event, when auto-analyze is disabled in configuration, the system should not trigger automatic analysis (analysis only occurs on explicit user command).

**Validates: Requirements 2.3**

### Property 7: File Change Detection and Queueing

*For any* file modification detected by the File_Watcher, the system should add that file to the Analysis_Queue for processing.

**Validates: Requirements 2.4, 2.5, 11.1, 11.2**

### Property 8: Analysis Progress Reporting

*For any* in-progress analysis operation, the system should emit progress updates that can be displayed to the user.

**Validates: Requirements 2.7**

### Property 9: Workspace Analysis Completeness

*For any* workspace analysis request, the system should analyze all supported file types in the workspace that don't match exclusion patterns.

**Validates: Requirements 3.1**

### Property 10: Exclusion Pattern Filtering

*For any* file that matches user-configured exclusion patterns, the system should not include it in analysis operations.

**Validates: Requirements 3.2, 17.6**

### Property 11: Analysis Progress Tracking

*For any* workspace-wide analysis operation, the Analysis_Queue should track and report progress including files processed, total files, and percent complete.

**Validates: Requirements 3.4**

### Property 12: Dashboard Update on Completion

*For any* completed analysis operation, the system should send aggregated results to the Webview_Dashboard for display.

**Validates: Requirements 3.5**

### Property 13: Analysis Result Persistence

*For any* analysis result, writing it to storage and then reading it back should produce an equivalent result (round-trip property).

**Validates: Requirements 3.6**

### Property 14: Issue Structure Validity

*For any* detected issue, it should have a valid category (bugs, code-smell, performance, security, maintainability, typescript-best-practices, accessibility), a valid severity (BLOCKER, CRITICAL, MAJOR, MINOR, INFO), and all required fields (file path, location, description).

**Validates: Requirements 4.1, 4.2, 4.3**

### Property 15: Health Score Bounds and Calculation

*For any* set of detected issues, the calculated Health_Score should be in the range [0, 100], with BLOCKER and CRITICAL issues weighted more heavily than MINOR and INFO issues, and an empty issue set producing a score of 100.

**Validates: Requirements 4.4, 4.5, 4.6, 4.7**

### Property 16: Dashboard Metric Display

*For any* analysis result, the rendered Webview_Dashboard HTML should contain the health score, issue counts by severity, issue counts by category, technical debt estimate, and file type breakdown.

**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5, 13.5**

### Property 17: Issue Sorting by Severity

*For any* list of issues displayed in the dashboard, the top issues should be sorted by severity in descending order (BLOCKER > CRITICAL > MAJOR > MINOR > INFO).

**Validates: Requirements 5.6**

### Property 18: Dashboard Auto-Refresh

*For any* analysis update that occurs while the dashboard is open, the Webview_Dashboard should receive an update message and refresh its display.

**Validates: Requirements 5.8**

### Property 19: AI Fix Suggestion Generation

*For any* issue where a user requests an AI-generated fix, the AI_Analyzer should generate a FixSuggestion containing a description, diff, confidence score, and context including related files.

**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 20: AI Suggestions Require Approval

*For any* AI-generated fix suggestion, the system should not automatically apply it to the file without explicit user approval.

**Validates: Requirements 6.6**

### Property 21: Approved Fix Application

*For any* AI-generated fix suggestion that receives user approval, the system should apply the changes to the target file.

**Validates: Requirements 6.7**

### Property 22: JSON-RPC Message Validity

*For any* message sent between Extension_Host and Context_Daemon, it should be valid JSON-RPC format and pass schema validation.

**Validates: Requirements 7.2, 9.1, 9.2, 9.6**

### Property 23: Daemon Crash Recovery

*For any* Context_Daemon crash event, the Extension_Host should detect the crash and automatically restart the daemon.

**Validates: Requirements 7.5, 14.4**

### Property 24: Daemon State Independence

*For any* analysis state maintained by the Context_Daemon, it should persist independently of Extension_Host restarts.

**Validates: Requirements 7.7**

### Property 25: Configuration Round-Trip and Hot-Reload

*For any* configuration change, the new settings should be persisted, retrievable, and applied immediately without requiring VS Code restart.

**Validates: Requirements 8.2, 8.5, 8.7**

### Property 26: JSON-RPC Retry with Exponential Backoff

*For any* failed JSON-RPC message transmission, the system should retry with exponentially increasing delays between attempts.

**Validates: Requirements 9.4**

### Property 27: Request Timeout Handling

*For any* JSON-RPC request where the Context_Daemon doesn't respond within the configured timeout duration, the Extension_Host should timeout the request and return an error.

**Validates: Requirements 9.5**

### Property 28: Invalid Message Handling

*For any* received message that fails schema validation, the system should log an error and discard the message without crashing.

**Validates: Requirements 9.7**

### Property 29: Unsupported File Type Handling

*For any* file with an unsupported file type, the system should skip analysis without generating errors.

**Validates: Requirements 10.9**

### Property 30: Incremental Analysis Preservation

*For any* file modification event, the system should preserve analysis results for all unmodified files while only re-analyzing the changed file.

**Validates: Requirements 11.3**

### Property 31: File Deletion Cleanup

*For any* file deletion event, the system should remove that file's analysis results from storage.

**Validates: Requirements 11.4**

### Property 32: File Rename Update

*For any* file rename event, the system should update the stored analysis results with the new file path.

**Validates: Requirements 11.5**

### Property 33: Hash-Based Change Detection

*For any* file where the content hash is unchanged from the previous analysis, the system should skip re-analysis.

**Validates: Requirements 11.6, 11.7, 15.4**

### Property 34: Concurrent Task Acceptance

*For any* set of analysis tasks submitted concurrently from multiple sources, the Analysis_Queue should accept and queue all tasks.

**Validates: Requirements 12.1**

### Property 35: FIFO Queue Processing

*For any* sequence of tasks added to the Analysis_Queue, they should be processed in first-in-first-out order.

**Validates: Requirements 12.2**

### Property 36: Queue Capacity Enforcement

*For any* attempt to add a task to a full Analysis_Queue, the system should reject the task with an appropriate error message.

**Validates: Requirements 12.3**

### Property 37: Task Status Tracking

*For any* task in the Analysis_Queue, its status should be one of: pending, in-progress, completed, or failed.

**Validates: Requirements 12.4**

### Property 38: Task Failure Isolation

*For any* task that fails during processing, the Analysis_Queue should log the error and continue processing remaining tasks without stopping.

**Validates: Requirements 12.5**

### Property 39: Analysis Cancellation

*For any* in-progress analysis operation, when the user cancels it, the system should stop processing and clear all pending tasks from the queue.

**Validates: Requirements 12.6, 12.7**

### Property 40: Technical Debt Calculation

*For any* set of issues, the calculated technical debt should be based on issue count, severity, and complexity, with BLOCKER issues weighted more heavily than INFO issues, and expressed as estimated time to fix in hours or days.

**Validates: Requirements 13.1, 13.2, 13.3, 13.4**

### Property 41: Technical Debt Trend Tracking

*For any* analysis result, the system should store the technical debt value with a timestamp to enable trend tracking over time.

**Validates: Requirements 13.6**

### Property 42: Debt Improvement Highlighting

*For any* analysis where technical debt decreases compared to the previous analysis, the dashboard should highlight the improvement.

**Validates: Requirements 13.7**

### Property 43: External Tool Failure Isolation

*For any* external tool that fails to execute, the system should log the error and continue with remaining tools without failing the entire analysis.

**Validates: Requirements 14.1**

### Property 44: Parse Error Handling

*For any* file that produces a parse error in the Static_Analyzer, the system should report the error and skip that file without crashing.

**Validates: Requirements 14.2**

### Property 45: AI Analyzer Error Messaging

*For any* AI_Analyzer failure when generating suggestions, the system should display an error message to the user.

**Validates: Requirements 14.3**

### Property 46: Network Timeout Handling

*For any* network request to AI providers that times out, the system should inform the user and allow retry.

**Validates: Requirements 14.5**

### Property 47: Error Logging with Context

*For any* error that occurs, the system should log it at error level with a stack trace and contextual information.

**Validates: Requirements 14.7, 20.3, 20.6**

### Property 48: Parallel File Analysis

*For any* set of files to analyze, the system should process multiple files in parallel (up to the configured concurrency limit) to maximize throughput.

**Validates: Requirements 15.1**

### Property 49: Concurrency Limit Enforcement

*For any* analysis operation, the number of concurrent file analyses should not exceed the configured maximum to avoid memory exhaustion.

**Validates: Requirements 15.2**

### Property 50: TypeScript Compiler Instance Reuse

*For any* sequence of TypeScript/JavaScript files analyzed by the Static_Analyzer, the same TypeScript compiler instance should be reused across files.

**Validates: Requirements 15.3**

### Property 51: File Change Debouncing

*For any* rapid sequence of file changes to the same file, the File_Watcher should debounce them into a single analysis trigger.

**Validates: Requirements 15.6**

### Property 52: Workspace Change Triggers Reload

*For any* workspace change event, the Extension_Host should reload configuration and restart analysis.

**Validates: Requirements 16.6**

### Property 53: AI Disabled Prevents External Requests

*For any* analysis operation when AI analysis is disabled, the system should not send any code to external AI services.

**Validates: Requirements 17.1**

### Property 54: AI Only Sends User-Requested Files

*For any* AI analysis operation when AI is enabled, the system should only send code for files explicitly requested by the user (never automatically).

**Validates: Requirements 17.2**

### Property 55: Secure API Key Storage

*For any* AI provider API key, it should be stored using VS Code's secret storage API, not in plain text configuration.

**Validates: Requirements 17.3**

### Property 56: Log Sanitization

*For any* log message, it should not contain sensitive information such as API keys or code content.

**Validates: Requirements 17.4**

### Property 57: HTTPS for AI Communication

*For any* data transmission to external AI providers, the system should use encrypted HTTPS connections.

**Validates: Requirements 17.7**

### Property 58: UI Interaction Debouncing

*For any* rapid sequence of user interactions in the Webview_Dashboard, they should be debounced to avoid excessive re-renders.

**Validates: Requirements 18.6**

### Property 59: Hidden Dashboard Pauses Updates

*For any* dashboard update when the Webview_Dashboard is not visible, the system should pause sending updates to conserve resources.

**Validates: Requirements 18.7**

### Property 60: JSON-RPC Message Logging

*For any* JSON-RPC message sent or received, the Extension_Host should log it at debug level.

**Validates: Requirements 20.1**

### Property 61: Analysis Operation Logging

*For any* analysis operation performed by the Context_Daemon, it should be logged at info level.

**Validates: Requirements 20.2**

### Property 62: Log File Rotation

*For any* log file that exceeds the configured size limit, the system should rotate it to prevent unbounded disk usage.

**Validates: Requirements 20.7**

## Error Handling

### Error Categories

The system handles errors in four main categories:

1. **External Tool Errors**
   - Tool not found or not executable
   - Tool execution timeout
   - Tool output parsing failure
   - Strategy: Log error, continue with remaining tools

2. **Analysis Errors**
   - File parse errors (syntax errors in source code)
   - AST traversal errors
   - Memory exhaustion during large file analysis
   - Strategy: Report error, skip problematic file, continue with remaining files

3. **Communication Errors**
   - JSON-RPC message transmission failure
   - Message schema validation failure
   - Daemon unresponsive or crashed
   - Strategy: Retry with exponential backoff, restart daemon if necessary

4. **AI Provider Errors**
   - API authentication failure
   - Network timeout
   - Rate limiting
   - Invalid response format
   - Strategy: Display error to user, allow retry, suggest alternative providers

### Error Recovery Strategies

**Daemon Crash Recovery:**
```typescript
async function handleDaemonCrash(): Promise<void> {
  logger.error('Context Daemon crashed, attempting restart')
  await stopDaemon()
  await delay(1000)
  await startDaemon()
  await retryFailedOperations()
}
```

**Exponential Backoff Retry:**
```typescript
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  let lastError: Error
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await operation()
    } catch (error) {
      lastError = error
      const delay = Math.pow(2, attempt) * 1000
      await sleep(delay)
    }
  }
  
  throw lastError
}
```

**Graceful Degradation:**
```typescript
async function analyzeWithDegradation(file: string): Promise<Issue[]> {
  const issues: Issue[] = []
  
  // Try external tools
  try {
    issues.push(...await runExternalTools(file))
  } catch (error) {
    logger.warn('External tools failed, continuing with static analysis', error)
  }
  
  // Try static analysis
  try {
    issues.push(...await runStaticAnalysis(file))
  } catch (error) {
    logger.error('Static analysis failed', error)
  }
  
  return issues
}
```

### Error Boundaries

**Extension Host Error Boundary:**
- All extension commands wrapped in try-catch
- Errors logged and displayed to user via VS Code notifications
- Extension never crashes VS Code

**Daemon Error Boundary:**
- All JSON-RPC handlers wrapped in try-catch
- Errors returned as JSON-RPC error responses
- Daemon process never exits due to unhandled errors

**Webview Error Boundary:**
- React error boundaries catch rendering errors
- Fallback UI displayed on error
- Error reported back to Extension Host

## Testing Strategy

### Dual Testing Approach

The CodeMore extension requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples of analysis operations
- Edge cases (empty files, malformed JSON-RPC messages, missing tools)
- Integration points (VS Code API, file system, child processes)
- Error conditions (parse failures, network timeouts, daemon crashes)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test references its design document property

### Property-Based Testing Configuration

**Library Selection:**
- TypeScript/JavaScript: Use `fast-check` library
- Minimum 100 iterations per property test (due to randomization)
- Each property test tagged with: `Feature: codemore-vscode-extension, Property {number}: {property_text}`

**Example Property Test:**
```typescript
import fc from 'fast-check'

// Feature: codemore-vscode-extension, Property 15: Health Score Bounds and Calculation
test('health score is always between 0 and 100', () => {
  fc.assert(
    fc.property(
      fc.array(arbitraryIssue()),
      (issues) => {
        const score = calculateHealthScore(issues)
        return score >= 0 && score <= 100
      }
    ),
    { numRuns: 100 }
  )
})

// Feature: codemore-vscode-extension, Property 13: Analysis Result Persistence
test('analysis results round-trip through storage', () => {
  fc.assert(
    fc.property(
      arbitraryAnalysisResult(),
      async (result) => {
        await storage.write(result)
        const retrieved = await storage.read(result.id)
        return deepEqual(result, retrieved)
      }
    ),
    { numRuns: 100 }
  )
})
```

### Test Organization

**Unit Tests:**
```
tests/
  unit/
    extension-host/
      activation.test.ts
      commands.test.ts
      daemon-manager.test.ts
    daemon/
      analysis-pipeline.test.ts
      analysis-queue.test.ts
      external-analyzer.test.ts
      static-analyzer.test.ts
      ai-analyzer.test.ts
    webview/
      dashboard.test.tsx
      components.test.tsx
```

**Property Tests:**
```
tests/
  properties/
    analysis-pipeline.property.test.ts
    health-score.property.test.ts
    queue-management.property.test.ts
    configuration.property.test.ts
    error-handling.property.test.ts
    persistence.property.test.ts
```

### Integration Testing

**VS Code Extension Testing:**
- Use `@vscode/test-electron` for integration tests
- Test extension activation, commands, webview creation
- Mock VS Code API where appropriate

**Daemon Integration Testing:**
- Test JSON-RPC communication between Extension Host and Daemon
- Test file watching and analysis triggering
- Test daemon crash recovery

**End-to-End Testing:**
- Create sample workspaces with known issues
- Trigger analysis and verify expected issues are detected
- Test AI fix suggestion flow with mock LLM responses

### Test Data Generators

**Arbitrary Issue Generator:**
```typescript
function arbitraryIssue(): fc.Arbitrary<Issue> {
  return fc.record({
    id: fc.uuid(),
    file: fc.string(),
    location: fc.record({
      startLine: fc.nat(),
      startColumn: fc.nat(),
      endLine: fc.nat(),
      endColumn: fc.nat()
    }),
    severity: fc.constantFrom('BLOCKER', 'CRITICAL', 'MAJOR', 'MINOR', 'INFO'),
    category: fc.constantFrom('bug', 'code-smell', 'performance', 'security', 
                              'maintainability', 'typescript-best-practices', 'accessibility'),
    message: fc.string(),
    rule: fc.string(),
    source: fc.constantFrom('biome', 'ruff', 'tflint', 'semgrep', 'checkov', 'static', 'ai'),
    metadata: fc.record({
      detectedAt: fc.date(),
      tool: fc.string(),
      codeSnippet: fc.string()
    })
  })
}
```

### Coverage Goals

- Unit test coverage: 80% minimum
- Property test coverage: All 62 correctness properties
- Integration test coverage: All major user workflows
- Critical paths (analysis pipeline, error handling): 95% coverage
