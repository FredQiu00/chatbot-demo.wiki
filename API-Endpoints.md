### chat-container: POST message history
- **Endpoint**: `/message-history`
- **Method**: POST
- **Body**:
  ```json
  {
    "userId": "<optional_user_id>",
    "message": "<array_of_messages_in_JSON_format>"
  }
### message-input: POST user prompt
- **Endpoint**: `/user-prompt`
- **Method**: POST
- **Body**:
  ```json
  {
    "userId": "<optional_user_id>",
    "modelId": "<optional_model_id>",
    "message": "<user_message>"
  }