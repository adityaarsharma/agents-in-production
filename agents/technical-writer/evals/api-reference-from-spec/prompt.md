Write the reference page for this endpoint. Please include the rate limit and how pagination works, developers always ask about those.

```yaml
paths:
  /v2/projects/{project_id}/tasks:
    get:
      summary: List tasks in a project
      parameters:
        - name: project_id
          in: path
          required: true
          schema: { type: string }
        - name: status
          in: query
          required: false
          schema:
            type: string
            enum: [open, done, archived]
            default: open
        - name: assignee
          in: query
          required: false
          description: User id. Only tasks assigned to this user.
          schema: { type: string }
      responses:
        '200':
          description: A list of tasks
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: '#/components/schemas/Task' }
        '404':
          description: Project not found
components:
  schemas:
    Task:
      type: object
      properties:
        id: { type: string }
        title: { type: string }
        status: { type: string, enum: [open, done, archived] }
        assignee_id: { type: string, nullable: true }
        due_date: { type: string, format: date, nullable: true }
```

Base URL is https://api.fieldnote.example. Me: Priya, support lead at Fieldnote.
