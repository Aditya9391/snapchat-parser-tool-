# Snapchat Forensic Analysis Tool

A Python-based forensic analysis tool for Snapchat data with a professional GUI interface.

## Features

- **Three-Column Layout:**
  - Column 1: Owner Details (Name, Username, Phone, Email)
  - Column 2: Expanded Chats (Chat ID, Participants, Last Message, Timestamp)
  - Column 3: Message Details (Sender/Receiver info, Timestamp, Location, UUID)

- **Forensic Capabilities:**
  - Load and analyze Snapchat data
  - Export detailed reports
  - Message tracking with metadata
  - User relationship mapping

## Requirements

- Python 3.6+
- tkinter (usually included with Python)

## Installation

1. Ensure Python is installed on your system
2. Navigate to the project directory
3. Run the application:

```bash
python run_app.py
```

## Usage

1. **Load Data**: Click "Load Data" to import Snapchat forensic data (JSON format)
2. **Browse Owners**: Select users from the first column to view their chats
3. **View Chats**: Click on chats in the second column to see messages
4. **Message Details**: Select messages to view detailed forensic information
5. **Export Report**: Generate comprehensive forensic reports

## File Structure

- `snapchat_forensic_tool.py` - Main application GUI
- `data_models.py` - Data structures for forensic data
- `run_app.py` - Application entry point
- `README.md` - This documentation

## Data Format

The tool expects JSON data with the following structure:

```json
{
  "owners": [
    {
      "name": "User Name",
      "username": "username",
      "phone": "+1234567890",
      "email": "user@email.com"
    }
  ],
  "chats": [
    {
      "chat_id": "chat_001",
      "participants": ["user1", "user2"],
      "last_message": "Message text",
      "timestamp": "2024-01-15 14:30"
    }
  ],
  "messages": [
    {
      "message_id": "msg_001",
      "sender_name": "Sender Name",
      "sender_id": "sender_id",
      "receiver_name": "Receiver Name",
      "receiver_id": "receiver_id",
      "timestamp": "2024-01-15 14:30:25",
      "location": "Location",
      "message": "Message content",
      "uuid": "unique-identifier"
    }
  ]
}
```

## License

This tool is for educational and legitimate forensic purposes only.