The messages sent and received with FudgeNet are JSON-strings structured as follows:
```typescript
{ idRoom?: string, command?: COMMAND, route?: ROUTE, idSource?: string, idTarget?: string, content?: { [key: string]: any } 
```