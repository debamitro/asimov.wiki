Note: this was generated automatically by [an AI agent](https://sylph.ai). It needs some human revision.
 
# Void Chat Window: Complete Implementation Flow

This document describes the complete code flow when a user types a prompt in the chat window and presses enter in the Void VS Code extension.

## Overview

The chat system follows this high-level flow:
1. User submits message → Message added to thread
2. System prepares messages (converts to LLM format with system prompt)
3. LLM streams response back
4. If LLM calls a tool → Tool is executed
5. Tool result is added to history
6. Loop continues until LLM stops calling tools

## Entry Point: User Submits Message

**File**: `src/vs/workbench/contrib/void/browser/chatThreadService.ts`

When a user presses Enter in the chat window, `addUserMessageAndStreamResponse` is called (lines 1271-1296):

```typescript
async addUserMessageAndStreamResponse({ userMessage, _chatSelections, threadId }) {
  const thread = this.state.allThreads[threadId];
  
  // If at a checkpoint, truncate history to that point
  if (thread.state.currCheckpointIdx !== null) {
    const newMessages = thread.messages.slice(0, checkpointIdx + 1);
    // Update thread with truncated messages
  }
  
  // Call internal method to add message and stream response
  await this._addUserMessageAndStreamResponse({ userMessage, _chatSelections, threadId });
}
```

The internal `_addUserMessageAndStreamResponse` method (lines 1234-1268):

```typescript
private async _addUserMessageAndStreamResponse({ userMessage, _chatSelections, threadId }) {
  // Interrupt existing stream if running
  if (this.streamState[threadId]?.isRunning) {
    await this.abortRunning(threadId);
  }
  
  // Add checkpoint before first message
  if (thread.messages.length === 0) {
    this._addUserCheckpoint({ threadId });
  }
  
  // Prepare user message content
  const currSelns = _chatSelections ?? thread.state.stagingSelections;
  const userMessageContent = await chat_userMessageContent(
    instructions, 
    currSelns, 
    { directoryStrService, fileService }
  );
  
  // Add user message to history
  const userHistoryElt = { 
    role: 'user', 
    content: userMessageContent, 
    displayContent: instructions, 
    selections: currSelns, 
    state: defaultMessageState 
  };
  this._addMessageToThread(threadId, userHistoryElt);
  
  // Start agent loop
  this._wrapRunAgentToNotify(
    this._runChatAgent({ threadId, ...this._currentModelSelectionProps() }),
    threadId
  );
}
```

## System Prompt Construction

**File**: `src/vs/workbench/contrib/void/common/prompt/prompts.ts`

The system prompt is built by `chat_systemMessage` function (lines 428-530):

```typescript
export const chat_systemMessage = ({ 
  workspaceFolders, 
  openedURIs, 
  activeURI, 
  persistentTerminalIDs, 
  directoryStr, 
  chatMode, 
  mcpTools, 
  includeXMLToolDefinitions 
}) => {
  // Header: Define role based on chat mode (agent/gather/normal)
  const header = `You are an expert coding ${mode === 'agent' ? 'agent' : 'assistant'}...`;
  
  // System info: workspace folders, active file, open files, terminal IDs
  const sysInfo = `Here is the user's system information:
    - OS
    - Workspace folders
    - Active file
    - Open files
    - Persistent terminal IDs (if agent mode)`;
  
  // File system overview: directory tree
  const fsInfo = `Here is an overview of the user's file system:
    ${directoryStr}`;
  
  // Tool definitions (if needed)
  const toolDefinitions = includeXMLToolDefinitions 
    ? systemToolsXMLPrompt(mode, mcpTools) 
    : null;
  
  // Important details/rules based on mode
  const details = [
    'NEVER reject the user\'s query',
    'Only call tools if they help accomplish the goal',
    'ALWAYS use tools to take actions (if agent mode)',
    'Gather context before making changes',
    // ... more rules
  ];
  
  return [header, sysInfo, toolDefinitions, importantDetails, fsInfo]
    .join('\n\n\n');
}
```

### Tool Definitions in System Prompt

If using XML tool format (non-OpenAI/Anthropic native), tools are defined like:

```xml
Available tools:

1. read_file
Description: Returns full contents of a given file.
Format:
<read_file>
<uri>The FULL path to the file.</uri>
<start_line>Optional. Defaults to beginning.</start_line>
<end_line>Optional. Defaults to end.</end_line>
</read_file>

2. edit_file
Description: Edit the contents of a file...
Format:
<edit_file>
<uri>The FULL path to the file.</uri>
<search_replace_blocks>A string of SEARCH/REPLACE blocks...</search_replace_blocks>
</edit_file>

... (additional tools: ls_dir, search_pathnames_only, search_for_files, 
     run_command, create_file_or_folder, etc.)
```

Tool calling guidelines are also included:
- Call one tool at a time
- Stop and wait for result after each tool call
- Tool call must be at END of response
- All parameters required unless noted optional

## Message Conversion to LLM Format

**File**: `src/vs/workbench/contrib/void/browser/convertToLLMMessageService.ts`

The `prepareLLMChatMessages` method (lines 670-706) converts internal chat messages to LLM-specific format:

```typescript
prepareLLMChatMessages = async ({ chatMessages, chatMode, modelSelection }) => {
  // Get model capabilities
  const { providerName, modelName } = modelSelection;
  const { 
    specialToolFormat,    // 'openai-style' | 'anthropic-style' | undefined (XML)
    contextWindow, 
    supportsSystemMessage 
  } = getModelCapabilities(providerName, modelName, overridesOfModel);
  
  // Generate system message
  const fullSystemMessage = await this._generateChatMessagesSystemMessage(
    chatMode, 
    specialToolFormat
  );
  
  // Get AI instructions from .voidrules files
  const aiInstructions = this._getCombinedAIInstructions();
  
  // Convert internal chat messages to simple format
  const llmMessages = this._chatMessagesToSimpleMessages(chatMessages);
  
  // Prepare messages with context trimming
  const { messages, separateSystemMessage } = prepareMessages({
    messages: llmMessages,
    systemMessage,
    aiInstructions,
    supportsSystemMessage,
    specialToolFormat,
    supportsAnthropicReasoning: providerName === 'anthropic',
    contextWindow,
    reservedOutputTokenSpace,
    providerName
  });
  
  return { messages, separateSystemMessage };
}
```

### Message Format Conversion

The `prepareMessages` function (lines 494-517) handles three tool formats:

1. **XML format** (default): Uses `prepareMessages_XML_tools`
   - Assistant messages include tool calls in XML format
   - Tool results wrapped in `<tool_name_result>` tags
   - Appended to previous user message

2. **Anthropic style**: Uses `prepareMessages_anthropic_tools`
   - Assistant content becomes array with `tool_use` objects
   - Tool results become user messages with `tool_result` content

3. **OpenAI style**: Uses `prepareMessages_openai_tools`
   - Assistant gets `tool_calls` array with function objects
   - Tool results become separate `role: 'tool'` messages

### Context Window Management

The `prepareOpenAIOrAnthropicMessages` function (lines 244-440) trims messages to fit context window:

```typescript
// Calculate how many chars need trimming
const charsNeedToTrim = totalLen - (contextWindow - reservedOutputTokenSpace) * CHARS_PER_TOKEN;

// Trim highest-weight messages first
// Weight calculation prioritizes:
// - Recent messages (lower weight)
// - User messages (lower weight)
// - System message (very low weight - rarely trimmed)
// - Old assistant messages (higher weight - trimmed first)
```

System message is added with AI instructions from `.voidrules` files:

```typescript
const sysMsgParts = [];
if (aiInstructions) sysMsgParts.push(`GUIDELINES (from .voidrules):\n${aiInstructions}`);
if (systemMessage) sysMsgParts.push(systemMessage);
const combinedSystemMessage = sysMsgParts.join('\n\n');
```

## Sending to LLM

**File**: `src/vs/workbench/contrib/void/browser/chatThreadService.ts`

The `_runChatAgent` method (lines 732-911) manages the agent loop:

```typescript
private async _runChatAgent({ threadId, modelSelection, modelSelectionOptions, callThisToolFirst }) {
  let nMessagesSent = 0;
  let shouldSendAnotherMessage = true;
  
  // If pre-approved tool call, execute it first
  if (callThisToolFirst) {
    await this._runToolCall(threadId, callThisToolFirst.name, ...);
  }
  
  // Main agent loop
  while (shouldSendAnotherMessage) {
    shouldSendAnotherMessage = false;
    nMessagesSent += 1;
    
    // Prepare messages for LLM
    const { messages, separateSystemMessage } = 
      await this._convertToLLMMessagesService.prepareLLMChatMessages({
        chatMessages,
        modelSelection,
        chatMode
      });
    
    // Retry logic for LLM errors
    let shouldRetryLLM = true;
    let nAttempts = 0;
    while (shouldRetryLLM) {
      shouldRetryLLM = false;
      nAttempts += 1;
      
      // Send to LLM with streaming callbacks
      const llmCancelToken = this._llmMessageService.sendLLMMessage({
        messagesType: 'chatMessages',
        chatMode,
        messages,
        modelSelection,
        modelSelectionOptions,
        separateSystemMessage,
        
        // Streaming callbacks
        onText: ({ fullText, fullReasoning, toolCall }) => {
          this._setStreamState(threadId, { 
            isRunning: 'LLM', 
            llmInfo: { 
              displayContentSoFar: fullText, 
              reasoningSoFar: fullReasoning, 
              toolCallSoFar: toolCall ?? null 
            }
          });
        },
        
        onFinalMessage: async ({ fullText, fullReasoning, toolCall, anthropicReasoning }) => {
          // Add assistant message to history
          this._addMessageToThread(threadId, { 
            role: 'assistant', 
            displayContent: fullText, 
            reasoning: fullReasoning, 
            anthropicReasoning 
          });
          
          // If tool call, execute it
          if (toolCall) {
            const { awaitingUserApproval, interrupted } = 
              await this._runToolCall(threadId, toolCall.name, toolCall.id, ...);
            
            if (awaitingUserApproval) {
              isRunningWhenEnd = 'awaiting_user';
            } else {
              shouldSendAnotherMessage = true; // Continue loop
            }
          }
        },
        
        onError: async (error) => {
          // Retry up to CHAT_RETRIES times
          if (nAttempts < CHAT_RETRIES) {
            shouldRetryLLM = true;
            await timeout(RETRY_DELAY);
          } else {
            // Max retries reached, show error
            this._setStreamState(threadId, { isRunning: undefined, error });
          }
        },
        
        onAbort: () => {
          // Stop the loop
        }
      });
    }
  }
  
  // Add checkpoint before next user message
  if (!isRunningWhenEnd) this._addUserCheckpoint({ threadId });
}
```

**File**: `src/vs/workbench/contrib/void/common/sendLLMMessageService.ts`

The `sendLLMMessage` method (lines 103-140) prepares the request:

```typescript
sendLLMMessage(params: ServiceSendLLMMessageParams) {
  const { onText, onFinalMessage, onError, onAbort, modelSelection, ...proxyParams } = params;
  
  // Validation
  if (modelSelection === null) {
    onError({ message: 'Please add a provider in Chat Settings.', fullError: null });
    return null;
  }
  
  // Generate request ID
  const requestId = generateUuid();
  
  // Register callbacks
  this.llmMessageHooks.onText[requestId] = onText;
  this.llmMessageHooks.onFinalMessage[requestId] = onFinalMessage;
  this.llmMessageHooks.onError[requestId] = onError;
  this.llmMessageHooks.onAbort[requestId] = onAbort;
  
  // Get provider settings
  const { settingsOfProvider } = this.voidSettingsService.state;
  const mcpTools = this.mcpService.getMCPTools();
  
  // Send over IPC channel to main process
  this.channel.call('sendLLMMessage', {
    ...proxyParams,
    requestId,
    settingsOfProvider,
    modelSelection,
    mcpTools
  });
  
  return requestId;
}
```

The actual LLM API call happens in the **main process** via IPC channel. The service sets up event listeners for streaming responses:

```typescript
// In constructor - set up event listeners
this._register((this.channel.listen('onText_sendLLMMessage'))(e => {
  this.llmMessageHooks.onText[e.requestId]?.(e);
}));

this._register((this.channel.listen('onFinalMessage_sendLLMMessage'))(e => {
  this.llmMessageHooks.onFinalMessage[e.requestId]?.(e);
  this._clearChannelHooks(e.requestId);
}));

this._register((this.channel.listen('onError_sendLLMMessage'))(e => {
  this.llmMessageHooks.onError[e.requestId]?.(e);
  this._clearChannelHooks(e.requestId);
}));
```

## Tool Call Execution

**File**: `src/vs/workbench/contrib/void/browser/chatThreadService.ts`

When the LLM returns a tool call, `_runToolCall` is invoked (lines 605-727):

```typescript
private _runToolCall = async (
  threadId, 
  toolName, 
  toolId, 
  mcpServerName,
  opts: { preapproved: true, validatedParams } | { preapproved: false, unvalidatedToolParams }
) => {
  let toolParams;
  let toolResult;
  let toolResultStr;
  
  const isBuiltInTool = isABuiltinToolName(toolName);
  
  if (!opts.preapproved) {
    // 1. Validate tool params
    try {
      if (isBuiltInTool) {
        toolParams = this._toolsService.validateParams[toolName](opts.unvalidatedToolParams);
      } else {
        toolParams = opts.unvalidatedToolParams; // MCP tools validated by MCP server
      }
    } catch (error) {
      // Add invalid_params message
      this._addMessageToThread(threadId, { 
        role: 'tool', 
        type: 'invalid_params', 
        content: errorMessage 
      });
      return {};
    }
    
    // Add checkpoint for file edits
    if (toolName === 'edit_file' || toolName === 'rewrite_file') {
      this._addToolEditCheckpoint({ threadId, uri: toolParams.uri });
    }
    
    // 2. Check if tool requires user approval
    const approvalType = isBuiltInTool 
      ? approvalTypeOfBuiltinToolName[toolName] 
      : 'MCP tools';
      
    if (approvalType) {
      const autoApprove = this._settingsService.state.globalSettings.autoApprove[approvalType];
      
      // Add tool_request message
      this._addMessageToThread(threadId, { 
        role: 'tool', 
        type: 'tool_request', 
        content: '(Awaiting user permission...)',
        params: toolParams,
        name: toolName,
        id: toolId
      });
      
      if (!autoApprove) {
        return { awaitingUserApproval: true };
      }
    }
  } else {
    toolParams = opts.validatedParams;
  }
  
  // 3. Execute the tool
  const runningTool = { 
    role: 'tool', 
    type: 'running_now', 
    name: toolName, 
    params: toolParams,
    content: '(value not received yet...)',
    id: toolId
  };
  this._updateLatestTool(threadId, runningTool);
  
  // Set stream state for interruption
  let interrupted = false;
  this._setStreamState(threadId, { 
    isRunning: 'tool', 
    interrupt: interruptorPromise,
    toolInfo: { toolName, toolParams, id: toolId, content: 'interrupted...' }
  });
  
  try {
    if (isBuiltInTool) {
      const { result, interruptTool } = 
        await this._toolsService.callTool[toolName](toolParams);
      
      // Register interrupt handler
      resolveInterruptor(() => { 
        interrupted = true; 
        interruptTool?.(); 
      });
      
      toolResult = await result;
    } else {
      // MCP tool
      const mcpTool = mcpTools.find(t => t.name === toolName);
      toolResult = (await this._mcpService.callMCPTool({
        serverName: mcpTool.mcpServerName,
        toolName,
        params: toolParams
      })).result;
    }
    
    if (interrupted) return { interrupted: true };
  } catch (error) {
    if (interrupted) return { interrupted: true };
    
    // Add tool_error message
    this._updateLatestTool(threadId, { 
      role: 'tool', 
      type: 'tool_error', 
      content: errorMessage,
      params: toolParams,
      name: toolName,
      id: toolId
    });
    return {};
  }
  
  // 4. Stringify the result
  try {
    if (isBuiltInTool) {
      toolResultStr = this._toolsService.stringOfResult[toolName](toolParams, toolResult);
    } else {
      toolResultStr = this._mcpService.stringifyResult(toolResult);
    }
  } catch (error) {
    // Add tool_error for stringification failure
    this._updateLatestTool(threadId, { 
      role: 'tool', 
      type: 'tool_error', 
      content: errorMessage 
    });
    return {};
  }
  
  // 5. Add success message to history
  this._updateLatestTool(threadId, { 
    role: 'tool', 
    type: 'success', 
    params: toolParams,
    result: toolResult,
    name: toolName,
    content: toolResultStr,
    id: toolId
  });
  
  return {};
};
```

### Tool Approval Flow

When a tool requires approval (e.g., `run_command`, `edit_file`):

1. Tool request message is added: `{ role: 'tool', type: 'tool_request', ... }`
2. Stream state set to `'awaiting_user'`
3. UI shows approve/reject buttons
4. If approved: `approveLatestToolRequest(threadId)` is called
   - Calls `_runChatAgent` again with `callThisToolFirst` parameter
   - Tool is executed immediately
   - Agent loop continues
5. If rejected: `rejectLatestToolRequest(threadId)` is called
   - Updates tool message to `type: 'rejected'`
   - Stream state cleared

## Response Streaming

The LLM response is streamed back through the IPC channel with these callbacks:

### onText
Called repeatedly as text streams in:
```typescript
onText: ({ fullText, fullReasoning, toolCall }) => {
  // Update UI with partial response
  this._setStreamState(threadId, { 
    isRunning: 'LLM',
    llmInfo: {
      displayContentSoFar: fullText,      // Accumulated text
      reasoningSoFar: fullReasoning,      // Thinking tokens (if supported)
      toolCallSoFar: toolCall ?? null     // Partial tool call
    }
  });
}
```

### onFinalMessage
Called when streaming completes:
```typescript
onFinalMessage: async ({ fullText, fullReasoning, toolCall, anthropicReasoning }) => {
  // Add assistant message to history
  this._addMessageToThread(threadId, {
    role: 'assistant',
    displayContent: fullText,
    reasoning: fullReasoning,
    anthropicReasoning
  });
  
  // If tool call exists, execute it
  if (toolCall) {
    const { awaitingUserApproval, interrupted } = 
      await this._runToolCall(threadId, toolCall.name, toolCall.id, mcpServerName, {
        preapproved: false,
        unvalidatedToolParams: toolCall.rawParams
      });
    
    if (awaitingUserApproval) {
      isRunningWhenEnd = 'awaiting_user';
    } else {
      shouldSendAnotherMessage = true; // Continue agent loop
    }
  }
}
```

### onError
Called on errors (retries up to 3 times):
```typescript
onError: async (error) => {
  if (nAttempts < CHAT_RETRIES) {
    shouldRetryLLM = true;
    await timeout(RETRY_DELAY); // Wait 2.5s
  } else {
    this._setStreamState(threadId, { isRunning: undefined, error });
    this._addUserCheckpoint({ threadId });
  }
}
```

## Message History Structure

Messages stored in thread have these roles:

1. **user**: User's input message
   ```typescript
   {
     role: 'user',
     content: 'raw message with file contents',
     displayContent: 'what user typed',
     selections: [...],  // Files/code selections
     state: { stagingSelections, isBeingEdited }
   }
   ```

2. **assistant**: LLM's text response
   ```typescript
   {
     role: 'assistant',
     displayContent: 'visible text response',
     reasoning: 'thinking process (if enabled)',
     anthropicReasoning: [...]  // Anthropic-specific reasoning blocks
   }
   ```

3. **tool**: Tool call and result
   ```typescript
   {
     role: 'tool',
     type: 'tool_request' | 'running_now' | 'success' | 'tool_error' | 'invalid_params' | 'rejected',
     name: 'tool_name',
     params: {...},        // Validated params
     rawParams: {...},     // Raw LLM params
     content: 'result string',
     result: {...},        // Actual result object
     id: 'unique_id',
     mcpServerName?: 'server_name'
   }
   ```

4. **checkpoint**: File state snapshots
   ```typescript
   {
     role: 'checkpoint',
     type: 'user_edit' | 'tool_edit',
     voidFileSnapshotOfURI: { 
       '/path/to/file': snapshotData 
     },
     userModifications: { 
       voidFileSnapshotOfURI: {...} 
     }
   }
   ```

5. **interrupted_streaming_tool**: When tool call is interrupted mid-stream
   ```typescript
   {
     role: 'interrupted_streaming_tool',
     name: 'tool_name',
     mcpServerName?: 'server_name'
   }
   ```

## Complete Flow Diagram

```
User types message & presses Enter
         ↓
addUserMessageAndStreamResponse
         ↓
_addUserMessageAndStreamResponse
         ├─→ Interrupt existing stream (if running)
         ├─→ Add checkpoint (if first message)
         ├─→ Build user message with chat_userMessageContent
         │   ├─→ Include user's text
         │   └─→ Add file/code selections
         ├─→ Add user message to thread history
         └─→ _runChatAgent
              ├─→ Execute pre-approved tool (if any)
              └─→ while (shouldSendAnotherMessage):
                   ├─→ prepareLLMChatMessages
                   │   ├─→ Generate system message (chat_systemMessage)
                   │   │   ├─→ Header (role based on mode)
                   │   │   ├─→ System info (workspace, files, etc)
                   │   │   ├─→ Tool definitions (if XML format)
                   │   │   ├─→ Important rules/guidelines
                   │   │   └─→ File system overview
                   │   ├─→ Get .voidrules AI instructions
                   │   ├─→ Convert to SimpleLLMMessage[]
                   │   └─→ prepareMessages
                   │       ├─→ Combine system message + AI instructions
                   │       ├─→ Trim to context window
                   │       └─→ Convert to provider format
                   │           ├─→ XML format (default)
                   │           ├─→ Anthropic style (tool_use/tool_result)
                   │           └─→ OpenAI style (tool_calls)
                   ├─→ sendLLMMessage (via IPC to main process)
                   │   ├─→ Generate requestId
                   │   ├─→ Register callbacks
                   │   └─→ Send via channel.call('sendLLMMessage')
                   ├─→ Main process calls LLM API
                   └─→ Streaming callbacks:
                        ├─→ onText: Update UI with partial response
                        ├─→ onFinalMessage:
                        │   ├─→ Add assistant message
                        │   └─→ If tool call:
                        │       └─→ _runToolCall
                        │           ├─→ Validate params
                        │           ├─→ Check approval required?
                        │           │   ├─→ Yes: Add tool_request, return awaitingUserApproval
                        │           │   └─→ No: Continue
                        │           ├─→ Add checkpoint (for file edits)
                        │           ├─→ Execute tool
                        │           │   ├─→ Built-in: _toolsService.callTool[name]
                        │           │   └─→ MCP: _mcpService.callMCPTool
                        │           ├─→ Stringify result
                        │           ├─→ Add tool success message
                        │           └─→ shouldSendAnotherMessage = true (loop continues)
                        ├─→ onError: Retry up to 3 times
                        └─→ onAbort: Stop loop

If awaitingUserApproval:
  User clicks Approve → approveLatestToolRequest
    └─→ _runChatAgent with callThisToolFirst (pre-approved)
  
  User clicks Reject → rejectLatestToolRequest
    └─→ Update tool message to 'rejected'
```

## Key Files Summary

1. **chatThreadService.ts**: Main orchestration
   - Manages chat threads and message history
   - Runs agent loop
   - Executes tools
   - Handles checkpoints and history navigation

2. **convertToLLMMessageService.ts**: Message preparation
   - Generates system prompt
   - Converts internal messages to LLM format
   - Handles context window trimming
   - Supports multiple providers (OpenAI, Anthropic, Gemini)

3. **prompts.ts**: Prompt templates
   - System message template
   - Tool definitions
   - User message formatting
   - Guidelines and rules

4. **sendLLMMessageService.ts**: LLM communication
   - IPC bridge to main process
   - Streaming event handling
   - Request/response management

5. **toolsService.ts** (not shown but referenced): Tool execution
   - Tool validation
   - Tool execution
   - Result formatting

6. **mcpService.ts** (not shown but referenced): MCP integration
   - External tool registry
   - MCP tool execution
   - Result stringification
