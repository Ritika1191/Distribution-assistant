# Requirements Document

## Introduction

The Distribution Assistant is an intelligent research participant management platform that leverages AI to streamline recruitment strategies and demographic targeting for research studies. The system enables researchers to analyze participant distributions and generate targeted recruitment lists through an intuitive multi-step workflow integrated with Rival platform APIs.

## Requirements

### Requirement 1

**User Story:** As a researcher, I want to select from available research domains, so that I can access the appropriate participant pools for my studies.

#### Acceptance Criteria

1. WHEN the system loads THEN it SHALL display two research domains: "ARG US Panel" and "ARG Canada Panel"
2. WHEN a user selects a research domain THEN the system SHALL persist the selection for the session
3. IF no research domain is selected THEN the system SHALL prevent progression to subsequent steps

### Requirement 2

**User Story:** As a researcher, I want to select a chat from my chosen research domain, so that I can work with specific survey participants.

#### Acceptance Criteria

1. WHEN a research domain is selected THEN the system SHALL fetch available chats from the Rival API
2. WHEN the chat list is displayed THEN the system SHALL show chat names and relevant metadata
3. WHEN a user selects a chat THEN the system SHALL persist the chat selection for session continuity
4. IF the Rival API is unavailable THEN the system SHALL display an appropriate error message

### Requirement 3

**User Story:** As a researcher, I want to view current distribution analysis for my selected chat, so that I can understand the existing participant status.

#### Acceptance Criteria

1. WHEN a chat is selected THEN the system SHALL fetch current distribution data from Rival API including participant_id, last_state, and changed_at
2. WHEN distribution data is retrieved THEN the system SHALL categorize participants by states: Queued, Delivering, Delivered, Unconfirmed, Entered, Incomplete, Completed, Disqualified, Over-quota, Failed, Cancelled
3. WHEN displaying metrics THEN the system SHALL show summary counts for Invited (queued + delivering + delivered + unconfirmed + entered + incomplete + completed + disqualified + over-quota + failed), Entered, Incomplete, Completed, Disqualified, and Over-quota
4. WHEN presenting data THEN the system SHALL provide visual representations of participant distributions

### Requirement 4

**User Story:** As a researcher, I want to select my processing mode, so that I can choose between filling remaining gaps or conducting fresh recruitment.

#### Acceptance Criteria

1. WHEN the distribution analysis is complete THEN the system SHALL present two processing mode options
2. WHEN "Fill Remaining Gaps" is selected THEN the system SHALL calculate participants needed accounting for completed surveys
3. WHEN "Fresh Recruitment" is selected THEN the system SHALL calculate full participant count regardless of previous activity
4. IF no processing mode is selected THEN the system SHALL prevent progression to target input

### Requirement 5

**User Story:** As a researcher, I want to input target criteria and conditions, so that I can specify my recruitment requirements.

#### Acceptance Criteria

1. WHEN the target input screen loads THEN the system SHALL provide fields for target completes, additional conditions, incidence rate, LOI completion rate, and chat exclusion settings
2. WHEN target completes are entered THEN the system SHALL accept both text-based criteria and table-formatted demographic breakdowns
3. WHEN incidence rate is entered THEN the system SHALL accept values between 0-100% with default of 100%
4. WHEN LOI completion rate is entered THEN the system SHALL accept values between 0-100% with default of 100%
5. WHEN chat exclusion is configured THEN the system SHALL support both "exclude" and "invite only" operators with specific status selection

### Requirement 6

**User Story:** As a researcher, I want AI-powered criteria processing, so that my natural language inputs are correctly interpreted and validated.

#### Acceptance Criteria

1. WHEN criteria are submitted THEN the system SHALL interpret natural language in target and additional conditions fields
2. WHEN processing criteria THEN the system SHALL validate against available profile attributes from Rival API
3. WHEN validation occurs THEN the system SHALL provide intelligent suggestions and error corrections
4. WHEN criteria contain logical operators THEN the system SHALL support AND/OR operations in interpretation
5. IF criteria cannot match available attributes THEN the system SHALL display validation errors and prevent progression

### Requirement 7

**User Story:** As a researcher, I want the system to execute queries and filter participants, so that I can get the right participant pool for my study.

#### Acceptance Criteria

1. WHEN validated criteria are processed THEN the system SHALL create structured queries for Rival API
2. WHEN filtering participants THEN the system SHALL exclude already invited participants from results
3. WHEN applying limits THEN the system SHALL respect target completion numbers when specified
4. WHEN sampling participants THEN the system SHALL use random sampling methodology
5. WHEN calculating participant counts THEN the system SHALL use formula: Target completes / (average response rate * incidence rate * LOI completion rate)
6. WHEN "Fill Remaining Gaps" mode is active THEN the system SHALL subtract completed counts from targets
7. WHEN "Fresh Recruitment" mode is active THEN the system SHALL ignore completed counts in calculations

### Requirement 8

**User Story:** As a researcher, I want the system to calculate accurate response rates for participant groups, so that invitation counts are properly estimated.

#### Acceptance Criteria

1. WHEN querying participants based on demographic conditions THEN the system SHALL retrieve Group_response_rate attribute for each matching participant from Rival API
2. WHEN calculating group response rates THEN the system SHALL average the Group_response_rate values for all participants matching the specific demographic criteria
3. WHEN computing participants to invite THEN the system SHALL use formula: Target completes / (average response rate * incidence rate * LOI completion rate)
4. IF Group_response_rate data is missing for participants THEN the system SHALL provide appropriate error handling or default values

### Requirement 9

**User Story:** As a researcher, I want to generate and export results, so that I can use the participant lists for my recruitment campaigns.

#### Acceptance Criteria

1. WHEN query execution completes THEN the system SHALL generate participant ID lists matching specified criteria
2. WHEN results are ready THEN the system SHALL provide CSV export functionality with participant IDs and metadata
3. WHEN displaying results THEN the system SHALL show result summaries with demographic breakdowns
4. WHEN presenting statistics THEN the system SHALL display invitation statistics and completion projections
5. WHEN input was provided in table format THEN the system SHALL present results in the same demographic table structure
6. WHEN displaying table results THEN each cell SHALL contain the following data in order: count to invite, response rate, incidence rate, target count
7. WHEN "Fill Remaining Gaps" mode is selected THEN each table cell SHALL also display completed count
8. WHEN "Fresh Recruitment" mode is selected THEN table cells SHALL NOT display completed count
9. WHEN formatting table cells THEN the system SHALL display data as: "[count] to invite, response rate: [percentage]%, incidence rate: [percentage]%, target: [number], completed: [number]" (completed line only shown in Fill Remaining Gaps mode)
10. IF insufficient participants are available THEN the system SHALL display warning messages about target feasibility