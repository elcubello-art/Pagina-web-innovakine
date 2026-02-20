---
name: mcp-builder
description: Use this skill when the user wants to create an MCP (Model Context Protocol) server. Trigger when the user asks to build an MCP server, integrate an external service with Claude via MCP, or create tools for LLM interaction with external APIs.
---

# MCP Server Development

Create high-quality MCP (Model Context Protocol) servers that facilitate LLM interaction with external services.

## Development Phases

### Phase 1: Research & Planning
- Understand modern MCP design principles
- Study the MCP protocol specification
- Review framework documentation
- Plan implementation strategy

### Phase 2: Implementation
- Project setup and core infrastructure
- Tool implementation with proper schemas and error handling
- Balance comprehensive API coverage with specialized workflow tools

### Phase 3: Review & Testing
- Code quality checks
- Verification using MCP Inspector
- Validate tool naming consistency

### Phase 4: Evaluation
- Create 10 complex, realistic test questions
- Validate that LLMs can effectively use your server

## Technology Stack

**Remote servers**: TypeScript with streamable HTTP (simplicity + scalability)
**Local servers**: stdio transport
**Alternative**: Python with FastMCP

## Critical Implementation Areas

### Schemas
- Use **Zod** (TypeScript) or **Pydantic** (Python) for input/output validation
- Include clear constraints and descriptions

### Error Messages
- Provide actionable guidance with specific next steps
- Never return generic errors

### Tool Annotations
```typescript
{
  readOnlyHint: true,      // Tool doesn't modify state
  destructiveHint: false,  // Tool is safe
  idempotentHint: true,    // Safe to retry
  openWorldHint: false     // Operates on known data
}
```

### Tool Naming
- Use consistent patterns with action-oriented descriptors
- Examples: `get_user`, `create_document`, `list_repositories`

## Design Principle

> Balance comprehensive API endpoint coverage with specialized workflow tools for maximum flexibility.
