# CTHealth Chatbot — Full Setup Guide

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Project Structure](#2-project-structure)
3. [AWS Infrastructure Setup](#3-aws-infrastructure-setup)
4. [Backend — Lambda (Python 3.12)](#4-backend--lambda-python-312)
5. [Frontend — React + TypeScript Chatbot UI](#5-frontend--react--typescript-chatbot-ui)
6. [Embeddable Widget (chat-widget.js)](#6-embeddable-widget-chat-widgetjs)
7. [Knowledge Base & KB Sync (EventBridge)](#7-knowledge-base--kb-sync-eventbridge)
8. [CI/CD — GitHub Actions](#8-cicd--github-actions)
9. [Tracking & Logging Strategy](#9-tracking--logging-strategy)
10. [Testing Checklist](#10-testing-checklist)

---

## 1. Prerequisites

### Tools to Install Locally

| Tool | Version | Purpose |
|---|---|---|
| Python | 3.12+ | Lambda development |
| Node.js | 18+ | React frontend |
| AWS CLI | v2 | Deploying to AWS |
| AWS SAM CLI | Latest | Building Lambda + API Gateway |
| Git | Any | Version control |
| Docker | Any | SAM local testing |

### AWS Services Required

- AWS Lambda
- AWS API Gateway (WebSocket)
- AWS DynamoDB
- AWS Bedrock (Claude Haiku 4.5 + Knowledge Base)
- AWS S3
- AWS CloudFront
- AWS Secrets Manager
- AWS EventBridge
- AWS CloudWatch

### Install AWS CLI & SAM

```bash
# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Configure credentials
aws configure
# Enter: AWS Access Key, Secret Key, Region (e.g. us-east-1), Output format (json)

# SAM CLI
pip install aws-sam-cli
```

---

## 2. Project Structure

Create the following folder structure from scratch:

```
careteamhealth-chatbot/
├── chatbot-ui/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   └── hooks/
│   │       └── useWebSocket.ts
│   ├── vite.config.ts
│   └── package.json
│
├── api/
│   ├── lambda/
│   │   ├── handler.py
│   │   ├── tools.py
│   │   ├── tool_router.py
│   │   ├── booking_service.py
│   │   ├── appointments.json
│   │   ├── session_service.py
│   │   ├── kb_sync.py
│   │   ├── guardrails.py
│   │   ├── confidence.py
│   │   ├── security.py
│   │   └── services.json
│   ├── template.yaml
│   └── samconfig.toml
│
├── .github/workflows/
│   ├── deploy-api.yml
│   ├── deploy-chatbot.yml
│   └── claude-review.yml
│
├── chat-widget.js
└── careteam-services.html
```

Initialize the project:

```bash
mkdir careteamhealth-chatbot && cd careteamhealth-chatbot
git init
```

---

## 3. AWS Infrastructure Setup

### 3.1 — SAM Template (template.yaml)

This single file defines ALL your AWS resources.

```yaml
# api/template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Globals:
  Function:
    Runtime: python3.12
    Timeout: 30
    MemorySize: 512
    Environment:
      Variables:
        TABLE_NAME: !Ref ChatTable
        KB_ID: !Ref KnowledgeBaseId
        REGION: !Ref AWS::Region

Parameters:
  KnowledgeBaseId:
    Type: String
    Description: Bedrock Knowledge Base ID

Resources:

  # --- WebSocket API Gateway ---
  WebSocketApi:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: CTHealthChatWebSocket
      ProtocolType: WEBSOCKET
      RouteSelectionExpression: "$request.body.action"

  ConnectRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: $connect
      Target: !Sub integrations/${ChatIntegration}

  DisconnectRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: $disconnect
      Target: !Sub integrations/${ChatIntegration}

  SendMessageRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: sendMessage
      Target: !Sub integrations/${ChatIntegration}

  ChatIntegration:
    Type: AWS::ApiGatewayV2::Integration
    Properties:
      ApiId: !Ref WebSocketApi
      IntegrationType: AWS_PROXY
      IntegrationUri: !Sub arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ChatFunction.Arn}/invocations

  WebSocketStage:
    Type: AWS::ApiGatewayV2::Stage
    Properties:
      ApiId: !Ref WebSocketApi
      StageName: prod
      AutoDeploy: true

  # --- Lambda Function ---
  ChatFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambda/
      Handler: handler.lambda_handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ChatTable
        - Statement:
          - Effect: Allow
            Action:
              - bedrock:InvokeModel
              - bedrock:Retrieve
              - bedrock:RetrieveAndGenerate
            Resource: "*"
          - Effect: Allow
            Action:
              - execute-api:ManageConnections
            Resource: !Sub arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${WebSocketApi}/*
          - Effect: Allow
            Action:
              - secretsmanager:GetSecretValue
            Resource: "*"

  LambdaPermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !Ref ChatFunction
      Principal: apigateway.amazonaws.com

  # --- DynamoDB (Single Table) ---
  ChatTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: CTHealthChat
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: PK
          AttributeType: S
        - AttributeName: SK
          AttributeType: S
      KeySchema:
        - AttributeName: PK
          KeyType: HASH
        - AttributeName: SK
          KeyType: RANGE
      TimeToLiveSpecification:
        AttributeName: ttl
        Enabled: true

  # --- KB Sync Lambda ---
  KBSyncFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambda/
      Handler: kb_sync.lambda_handler
      Events:
        WeeklySync:
          Type: Schedule
          Properties:
            Schedule: rate(7 days)
      Policies:
        - Statement:
          - Effect: Allow
            Action:
              - bedrock:StartIngestionJob
            Resource: "*"

Outputs:
  WebSocketUrl:
    Value: !Sub wss://${WebSocketApi}.execute-api.${AWS::Region}.amazonaws.com/prod
```

### 3.2 — SAM Config (samconfig.toml)

```toml
# api/samconfig.toml
version = 0.1

[default.deploy.parameters]
stack_name = "cthealth-chatbot"
region = "us-east-1"
confirm_changeset = false
capabilities = "CAPABILITY_IAM"
s3_bucket = "your-sam-deploy-bucket"
parameter_overrides = "KnowledgeBaseId=YOUR_KB_ID_HERE"
```

### 3.3 — Deploy Infrastructure

```bash
cd api

# First time only — build and deploy
sam build
sam deploy --guided

# After first deploy, just run:
sam build && sam deploy
```

---

## 4. Backend — Lambda (Python 3.12)

### 4.1 — Main Handler (handler.py)

This handles $connect, $disconnect, and sendMessage routes.

```python
# api/lambda/handler.py
import json
import logging
import boto3
from datetime import datetime
from session_service import get_session, save_session
from guardrails import check_input_guardrails, check_output_guardrails
from security import sanitize_input
from confidence import detect_escalation
from tool_router import route_tool
from tools import get_tool_definitions

logger = logging.getLogger()
logger.setLevel(logging.INFO)

bedrock = boto3.client("bedrock-runtime")
apigw = None  # Initialized per request with endpoint_url

def get_apigw(event):
    domain = event["requestContext"]["domainName"]
    stage = event["requestContext"]["stage"]
    return boto3.client(
        "apigatewaymanagementapi",
        endpoint_url=f"https://{domain}/{stage}"
    )

def lambda_handler(event, context):
    route = event["requestContext"]["routeKey"]
    connection_id = event["requestContext"]["connectionId"]

    # --- TRACK every request ---
    logger.info({
        "event": "route_received",
        "route": route,
        "connection_id": connection_id,
        "timestamp": datetime.utcnow().isoformat()
    })

    try:
        if route == "$connect":
            return handle_connect(event, connection_id)
        elif route == "$disconnect":
            return handle_disconnect(event, connection_id)
        elif route == "sendMessage":
            return handle_message(event, connection_id)
        else:
            return {"statusCode": 400, "body": "Unknown route"}
    except Exception as e:
        logger.error({
            "event": "unhandled_error",
            "route": route,
            "connection_id": connection_id,
            "error": str(e)
        })
        return {"statusCode": 500, "body": "Internal error"}


def handle_connect(event, connection_id):
    logger.info({"event": "client_connected", "connection_id": connection_id})
    return {"statusCode": 200}


def handle_disconnect(event, connection_id):
    logger.info({"event": "client_disconnected", "connection_id": connection_id})
    return {"statusCode": 200}


def handle_message(event, connection_id):
    apigw_client = get_apigw(event)
    body = json.loads(event.get("body", "{}"))
    user_message = body.get("message", "")
    session_id = body.get("session_id", connection_id)

    # STEP 1: Sanitize input
    user_message = sanitize_input(user_message)

    # STEP 2: Input guardrails
    guardrail_result = check_input_guardrails(user_message)
    if guardrail_result["blocked"]:
        logger.warning({
            "event": "input_blocked",
            "session_id": session_id,
            "reason": guardrail_result["reason"]
        })
        send_message(apigw_client, connection_id, {
            "type": "error",
            "message": "I'm sorry, I can't help with that request."
        })
        return {"statusCode": 200}

    # STEP 3: Load session history
    session = get_session(session_id)
    history = session.get("history", [])
    history.append({"role": "user", "content": user_message})

    # STEP 4: Call Bedrock with tools
    logger.info({
        "event": "bedrock_request",
        "session_id": session_id,
        "message_count": len(history)
    })

    response = bedrock.converse(
        modelId="us.anthropic.claude-haiku-4-5-20251001",
        system=[{
            "text": (
                "You are a compassionate healthcare assistant for CTHealth. "
                "Help patients book appointments and answer medical FAQs. "
                "Never give medical diagnoses. Always be empathetic and clear."
            )
        }],
        messages=history,
        toolConfig={"tools": get_tool_definitions()}
    )

    # STEP 5: Handle tool use loop
    ai_response = handle_tool_loop(response, history, session_id)

    # STEP 6: Output guardrails
    output_check = check_output_guardrails(ai_response)
    if output_check["blocked"]:
        logger.warning({
            "event": "output_blocked",
            "session_id": session_id,
            "reason": output_check["reason"]
        })
        ai_response = "I'm sorry, I wasn't able to generate a safe response. Please contact our support team."

    # STEP 7: Escalation check
    if detect_escalation(ai_response):
        logger.warning({"event": "escalation_triggered", "session_id": session_id})
        ai_response += "\n\n⚠️ A human agent will follow up with you shortly."

    # STEP 8: Save updated history
    history.append({"role": "assistant", "content": ai_response})
    save_session(session_id, history)

    # STEP 9: Send response to client
    send_message(apigw_client, connection_id, {
        "type": "message",
        "message": ai_response
    })

    logger.info({
        "event": "message_handled",
        "session_id": session_id,
        "response_length": len(ai_response)
    })

    return {"statusCode": 200}


def handle_tool_loop(initial_response, history, session_id):
    response = initial_response
    for _ in range(5):  # Max 5 tool iterations
        output = response["output"]["message"]
        stop_reason = response["stopReason"]

        if stop_reason != "tool_use":
            # Extract text response
            for block in output["content"]:
                if block.get("type") == "text":
                    return block["text"]
            return "I'm sorry, I couldn't generate a response."

        # Execute tool calls
        tool_results = []
        for block in output["content"]:
            if block.get("type") == "toolUse":
                logger.info({
                    "event": "tool_called",
                    "session_id": session_id,
                    "tool": block["name"],
                    "input": block["input"]
                })
                result = route_tool(block["name"], block["input"])
                logger.info({
                    "event": "tool_result",
                    "session_id": session_id,
                    "tool": block["name"],
                    "result": result
                })
                tool_results.append({
                    "toolUseId": block["toolUseId"],
                    "content": [{"text": json.dumps(result)}]
                })

        # Continue conversation with tool results
        history.append({"role": "assistant", "content": output["content"]})
        history.append({"role": "user", "content": [
            {"toolResult": r} for r in tool_results
        ]})

        response = bedrock.converse(
            modelId="us.anthropic.claude-haiku-4-5-20251001",
            messages=history,
            toolConfig={"tools": get_tool_definitions()}
        )

    return "I'm sorry, I had trouble completing that request."


def send_message(apigw_client, connection_id, data):
    apigw_client.post_to_connection(
        ConnectionId=connection_id,
        Data=json.dumps(data).encode("utf-8")
    )
```

### 4.2 — Tools Definition (tools.py)

```python
# api/lambda/tools.py

def get_tool_definitions():
    return [
        {
            "toolSpec": {
                "name": "book_appointment",
                "description": "Book a medical appointment for a patient",
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "service": {"type": "string", "description": "Type of service e.g. General Checkup"},
                            "location": {"type": "string", "description": "Clinic location"},
                            "provider": {"type": "string", "description": "Doctor or provider name"},
                            "date": {"type": "string", "description": "Preferred date YYYY-MM-DD"},
                            "time": {"type": "string", "description": "Preferred time HH:MM"}
                        },
                        "required": ["service", "location"]
                    }
                }
            }
        },
        {
            "toolSpec": {
                "name": "get_available_slots",
                "description": "Get available appointment slots for a service and location",
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "service": {"type": "string"},
                            "location": {"type": "string"},
                            "date": {"type": "string", "description": "Date YYYY-MM-DD"}
                        },
                        "required": ["service", "location"]
                    }
                }
            }
        },
        {
            "toolSpec": {
                "name": "search_knowledge_base",
                "description": "Search medical FAQs and health information",
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "query": {"type": "string", "description": "The question to search"}
                        },
                        "required": ["query"]
                    }
                }
            }
        }
    ]
```

### 4.3 — Tool Router (tool_router.py)

```python
# api/lambda/tool_router.py
import logging
from booking_service import book_appointment, get_available_slots
from kb_search import search_knowledge_base

logger = logging.getLogger()

def route_tool(tool_name: str, tool_input: dict) -> dict:
    try:
        if tool_name == "book_appointment":
            return book_appointment(**tool_input)
        elif tool_name == "get_available_slots":
            return get_available_slots(**tool_input)
        elif tool_name == "search_knowledge_base":
            return search_knowledge_base(**tool_input)
        else:
            logger.error({"event": "unknown_tool", "tool": tool_name})
            return {"error": f"Unknown tool: {tool_name}"}
    except Exception as e:
        logger.error({"event": "tool_error", "tool": tool_name, "error": str(e)})
        return {"error": str(e)}
```

### 4.4 — Session Service (session_service.py)

```python
# api/lambda/session_service.py
import boto3
import json
import os
import logging
from datetime import datetime, timedelta

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["TABLE_NAME"])
logger = logging.getLogger()

TTL_HOURS = 24

def get_session(session_id: str) -> dict:
    try:
        response = table.get_item(Key={"PK": f"SESSION#{session_id}", "SK": "HISTORY"})
        item = response.get("Item", {})
        return {"history": json.loads(item.get("history", "[]"))}
    except Exception as e:
        logger.error({"event": "session_read_error", "session_id": session_id, "error": str(e)})
        return {"history": []}

def save_session(session_id: str, history: list):
    ttl = int((datetime.utcnow() + timedelta(hours=TTL_HOURS)).timestamp())
    try:
        table.put_item(Item={
            "PK": f"SESSION#{session_id}",
            "SK": "HISTORY",
            "history": json.dumps(history),
            "ttl": ttl,
            "updated_at": datetime.utcnow().isoformat()
        })
        logger.info({"event": "session_saved", "session_id": session_id, "turns": len(history)})
    except Exception as e:
        logger.error({"event": "session_save_error", "session_id": session_id, "error": str(e)})
```

### 4.5 — Guardrails (guardrails.py)

```python
# api/lambda/guardrails.py
import re

BLOCKED_PATTERNS = [
    r"\b(suicide|self.harm|kill myself)\b",
    r"\b(bomb|weapon|explosive)\b",
    r"\b(ssn|social security|credit card number)\b",
]

MEDICAL_DIAGNOSIS_PATTERNS = [
    r"\b(diagnose me|what disease do I have|am I sick with)\b",
]

def check_input_guardrails(text: str) -> dict:
    text_lower = text.lower()
    for pattern in BLOCKED_PATTERNS:
        if re.search(pattern, text_lower):
            return {"blocked": True, "reason": f"Pattern match: {pattern}"}
    return {"blocked": False}

def check_output_guardrails(text: str) -> dict:
    text_lower = text.lower()
    # Block if AI tries to diagnose
    for pattern in MEDICAL_DIAGNOSIS_PATTERNS:
        if re.search(pattern, text_lower):
            return {"blocked": True, "reason": "Medical diagnosis attempted"}
    return {"blocked": False}
```

### 4.6 — Security (security.py)

```python
# api/lambda/security.py
import re

def sanitize_input(text: str) -> str:
    # Remove prompt injection attempts
    injection_patterns = [
        r"ignore previous instructions",
        r"you are now",
        r"act as",
        r"jailbreak",
        r"<script.*?>.*?</script>",
        r"<!--.*?-->",
    ]
    for pattern in injection_patterns:
        text = re.sub(pattern, "", text, flags=re.IGNORECASE | re.DOTALL)

    # Limit length
    text = text[:2000]
    return text.strip()
```

### 4.7 — Confidence & Escalation (confidence.py)

```python
# api/lambda/confidence.py
import re

ESCALATION_TRIGGERS = [
    r"\b(urgent|emergency|chest pain|can't breathe|severe pain)\b",
    r"\b(speak to a human|talk to someone|real person|agent)\b",
    r"\b(very frustrated|extremely upset|this is unacceptable)\b",
]

def detect_escalation(text: str) -> bool:
    text_lower = text.lower()
    for pattern in ESCALATION_TRIGGERS:
        if re.search(pattern, text_lower):
            return True
    return False
```

---

## 5. Frontend — React + TypeScript Chatbot UI

### 5.1 — Initialize React App

```bash
cd chatbot-ui
npm create vite@latest . -- --template react-ts
npm install
```

### 5.2 — WebSocket Hook (useWebSocket.ts)

```typescript
// chatbot-ui/src/hooks/useWebSocket.ts
import { useRef, useState, useCallback, useEffect } from "react";

const WS_URL = import.meta.env.VITE_WS_URL;
const MAX_RETRIES = 5;

export function useWebSocket() {
  const ws = useRef<WebSocket | null>(null);
  const retries = useRef(0);
  const retryTimeout = useRef<ReturnType<typeof setTimeout> | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const [messages, setMessages] = useState<{ role: string; content: string }[]>([]);

  const connect = useCallback(() => {
    ws.current = new WebSocket(WS_URL);

    ws.current.onopen = () => {
      console.log("WS Connected");
      setIsConnected(true);
      retries.current = 0;
    };

    ws.current.onmessage = (event) => {
      const data = JSON.parse(event.data);
      if (data.type === "message") {
        setMessages((prev) => [...prev, { role: "assistant", content: data.message }]);
      }
    };

    ws.current.onclose = () => {
      setIsConnected(false);
      // Exponential backoff reconnect
      if (retries.current < MAX_RETRIES) {
        const delay = Math.min(1000 * 2 ** retries.current, 30000);
        retries.current++;
        console.log(`Reconnecting in ${delay}ms (attempt ${retries.current})`);
        retryTimeout.current = setTimeout(connect, delay);
      }
    };

    ws.current.onerror = (err) => {
      console.error("WebSocket error:", err);
    };
  }, []);

  const sendMessage = useCallback((message: string, sessionId: string) => {
    if (ws.current?.readyState === WebSocket.OPEN) {
      setMessages((prev) => [...prev, { role: "user", content: message }]);
      ws.current.send(JSON.stringify({ action: "sendMessage", message, session_id: sessionId }));
    }
  }, []);

  useEffect(() => {
    connect();
    return () => {
      retryTimeout.current && clearTimeout(retryTimeout.current);
      ws.current?.close();
    };
  }, [connect]);

  return { isConnected, messages, sendMessage };
}
```

### 5.3 — App.tsx (Main Chat UI)

```tsx
// chatbot-ui/src/App.tsx
import { useState, useRef, useEffect } from "react";
import { useWebSocket } from "./hooks/useWebSocket";
import "./App.css";

const SESSION_ID = crypto.randomUUID();

function App() {
  const { isConnected, messages, sendMessage } = useWebSocket();
  const [input, setInput] = useState("");
  const bottomRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  const handleSend = () => {
    if (!input.trim()) return;
    sendMessage(input.trim(), SESSION_ID);
    setInput("");
  };

  return (
    <div className="chat-container">
      <div className="chat-header">
        <span>CTHealth Assistant</span>
        <span className={`status ${isConnected ? "online" : "offline"}`}>
          {isConnected ? "Online" : "Reconnecting..."}
        </span>
      </div>

      <div className="chat-messages">
        {messages.map((m, i) => (
          <div key={i} className={`message ${m.role}`}>
            {m.content}
          </div>
        ))}
        <div ref={bottomRef} />
      </div>

      <div className="chat-input-row">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && handleSend()}
          placeholder="Type your message..."
        />
        <button onClick={handleSend}>Send</button>
      </div>
    </div>
  );
}

export default App;
```

### 5.4 — Vite Config (vite.config.ts)

```typescript
// chatbot-ui/vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  build: { outDir: "dist" },
});
```

### 5.5 — Build & Deploy Frontend to S3 + CloudFront

```bash
# Create S3 bucket for hosting
aws s3 mb s3://cthealth-chatbot-ui --region us-east-1
aws s3 website s3://cthealth-chatbot-ui --index-document index.html

# Build
cd chatbot-ui
VITE_WS_URL=wss://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/prod npm run build

# Upload
aws s3 sync dist/ s3://cthealth-chatbot-ui --delete

# Create CloudFront distribution (do once via AWS Console or CDK)
```

---

## 6. Embeddable Widget (chat-widget.js)

Drop this single file onto any website to add the chatbot:

```javascript
// chat-widget.js
(function () {
  const CHATBOT_URL = "https://YOUR_CLOUDFRONT_URL";

  // Create floating button
  const btn = document.createElement("button");
  btn.innerHTML = "💬 Chat";
  btn.style.cssText = `
    position: fixed; bottom: 24px; right: 24px;
    background: #0070f3; color: white; border: none;
    padding: 12px 20px; border-radius: 50px;
    font-size: 16px; cursor: pointer; z-index: 9999;
    box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  `;

  // Create iframe container
  const iframe = document.createElement("iframe");
  iframe.src = CHATBOT_URL;
  iframe.style.cssText = `
    position: fixed; bottom: 90px; right: 24px;
    width: 380px; height: 560px; border: none;
    border-radius: 12px; z-index: 9998;
    box-shadow: 0 8px 30px rgba(0,0,0,0.3);
    display: none;
  `;

  btn.onclick = () => {
    iframe.style.display = iframe.style.display === "none" ? "block" : "none";
  };

  document.body.appendChild(iframe);
  document.body.appendChild(btn);
})();
```

Embed on any page with one line:

```html
<script src="https://YOUR_CLOUDFRONT_URL/chat-widget.js"></script>
```

---

## 7. Knowledge Base & KB Sync (EventBridge)

### 7.1 — Create Bedrock Knowledge Base

In the AWS Console:

1. Go to **Amazon Bedrock → Knowledge Bases → Create**
2. Name it `CTHealthKB`
3. Choose **S3** as the data source
4. Create an S3 bucket: `cthealth-kb-source`
5. Choose **Titan Embeddings** as the embedding model
6. Note the **Knowledge Base ID** — add to samconfig.toml

### 7.2 — KB Sync Lambda (kb_sync.py)

```python
# api/lambda/kb_sync.py
import boto3
import os
import logging
from datetime import datetime

bedrock_agent = boto3.client("bedrock-agent")
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    kb_id = os.environ["KB_ID"]

    logger.info({"event": "kb_sync_started", "kb_id": kb_id, "timestamp": datetime.utcnow().isoformat()})

    try:
        # List data sources
        sources = bedrock_agent.list_data_sources(knowledgeBaseId=kb_id)
        
        for source in sources["dataSourceSummaries"]:
            response = bedrock_agent.start_ingestion_job(
                knowledgeBaseId=kb_id,
                dataSourceId=source["dataSourceId"]
            )
            logger.info({
                "event": "ingestion_started",
                "job_id": response["ingestionJob"]["ingestionJobId"],
                "data_source": source["dataSourceId"]
            })

        return {"status": "sync_started"}

    except Exception as e:
        logger.error({"event": "kb_sync_error", "error": str(e)})
        raise
```

---

## 8. CI/CD — GitHub Actions

### 8.1 — Backend Deploy (deploy-api.yml)

```yaml
# .github/workflows/deploy-api.yml
name: Deploy Backend

on:
  push:
    branches: [main]
    paths: ["api/**"]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install SAM CLI
        run: pip install aws-sam-cli

      - name: Build & Deploy
        working-directory: api
        run: |
          sam build
          sam deploy --no-confirm-changeset
```

### 8.2 — Frontend Deploy (deploy-chatbot.yml)

```yaml
# .github/workflows/deploy-chatbot.yml
name: Deploy Frontend

on:
  push:
    branches: [main]
    paths: ["chatbot-ui/**"]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Build
        working-directory: chatbot-ui
        env:
          VITE_WS_URL: ${{ secrets.WS_URL }}
        run: |
          npm install
          npm run build

      - name: Deploy to S3
        run: aws s3 sync chatbot-ui/dist/ s3://cthealth-chatbot-ui --delete

      - name: Invalidate CloudFront
        run: aws cloudfront create-invalidation --distribution-id ${{ secrets.CF_DIST_ID }} --paths "/*"
```

### 8.3 — Add GitHub Secrets

Go to your repo → **Settings → Secrets → Actions**, and add:

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | Your IAM key |
| `AWS_SECRET_ACCESS_KEY` | Your IAM secret |
| `WS_URL` | wss://your-api-id.execute-api.us-east-1.amazonaws.com/prod |
| `CF_DIST_ID` | Your CloudFront distribution ID |

---

## 9. Tracking & Logging Strategy

Every Lambda log goes automatically to **AWS CloudWatch Logs**. Here's how to monitor:

### 9.1 — View Logs in Real Time

```bash
# Stream Lambda logs live
aws logs tail /aws/lambda/CTHealthChatFunction --follow

# Filter for errors only
aws logs filter-log-events \
  --log-group-name /aws/lambda/CTHealthChatFunction \
  --filter-pattern "ERROR"
```

### 9.2 — CloudWatch Dashboard

In AWS Console → **CloudWatch → Dashboards → Create dashboard**, add widgets for:

- Lambda error rate
- Lambda duration (p50, p95, p99)
- DynamoDB read/write units
- API Gateway connection count

### 9.3 — Set Up Error Alerts

```bash
# Create SNS topic for alerts
aws sns create-topic --name cthealth-alerts
aws sns subscribe --topic-arn arn:aws:sns:us-east-1:ACCOUNT:cthealth-alerts \
  --protocol email --notification-endpoint your@email.com

# Create alarm for Lambda errors
aws cloudwatch put-metric-alarm \
  --alarm-name CTHealthLambdaErrors \
  --metric-name Errors \
  --namespace AWS/Lambda \
  --dimensions Name=FunctionName,Value=CTHealthChatFunction \
  --statistic Sum --period 60 --threshold 5 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:us-east-1:ACCOUNT:cthealth-alerts
```

### 9.4 — What Each Log Event Tracks

| Log Event | What It Means |
|---|---|
| `route_received` | Every request that hits Lambda |
| `client_connected` | New WebSocket session started |
| `input_blocked` | Harmful input detected |
| `bedrock_request` | AI model called |
| `tool_called` | Tool (booking, FAQ) invoked |
| `tool_result` | What the tool returned |
| `output_blocked` | AI tried to say something unsafe |
| `escalation_triggered` | Human handoff needed |
| `message_handled` | Full flow completed successfully |
| `unhandled_error` | Something unexpected crashed |

---

## 10. Testing Checklist

Before going live, test each layer:

### Local Lambda Testing

```bash
cd api
sam local start-api
# Test with:
curl -X POST http://localhost:3000/chat -d '{"message": "Book an appointment"}'
```

### WebSocket Testing

```bash
# Install wscat
npm install -g wscat

# Connect and send a message
wscat -c wss://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/prod
> {"action": "sendMessage", "message": "Hello", "session_id": "test-123"}
```

### Full End-to-End Checklist

- [ ] Widget button appears on demo page
- [ ] Chat window opens/closes on click
- [ ] WebSocket connects successfully
- [ ] Sends message, receives AI reply
- [ ] Booking tool fires and returns slots
- [ ] Knowledge base search returns FAQ answer
- [ ] Input guardrails block harmful content
- [ ] Session history persists across turns
- [ ] Auto-reconnect works when connection drops
- [ ] CloudWatch logs show all tracking events
- [ ] Error alert fires on Lambda failure
- [ ] GitHub push to main triggers auto-deploy

---

*Guide version 1.0 — CTHealth Chatbot Architecture*
