# House Cleaning Accountability App

A local web application designed to help ADHD users stay accountable for cleaning their house through visual progress tracking, daily reminders, motivational elements, and straightforward navigation.

## Features

### 🎯 ADHD-Friendly Design
- **Visual Progress Tracking**: Color-coded progress bars (green for 8+, yellow for 5-7, red for <5)
- **Gamification**: Streak counter for consecutive days of uploads
- **Motivational Elements**: Daily inspirational quotes
- **Simple Navigation**: Clean, intuitive interface

### 📊 Dashboard
- Overview of all rooms (Kitchen, Living Room, Dining Room, Shower)
- Current cleanliness grades with visual progress bars
- Bar chart showing latest grades across all rooms
- Streak counter and motivational quotes
- Quick access to individual room pages

### 🏠 Room Management
- Dedicated page for each room (`/room/kitchen`, `/room/living-room`, etc.)
- Daily photo upload functionality
- **AI-powered cleanliness grading (1-10 scale)** - Now powered by Grok API!
- **Automated to-do list generation** - AI analyzes photos and generates specific cleaning tasks
- Progress history with photos and grades
- Line charts showing progress over time
- Interactive todo list with checkboxes

### 💾 Data Storage
- SQLite database for persistence
- Local photo storage in `static/uploads/`
- Data survives application restarts

## Tech Stack

- **Backend**: Python 3 with Flask
- **Database**: SQLite
- **Frontend**: Bootstrap 5, Chart.js (via CDN)
- **AI Integration**: Grok API (placeholder implementation)
- **File Storage**: Local file system

## Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Step 1: Clone or Download
```bash
# If using git
git clone <repository-url>
cd House

# Or simply download and extract the files
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Run the Application
```bash
python app.py
```

### Step 4: Access the Application
Open your web browser and navigate to:
```
http://localhost:5000
```

## Usage Guide

### Getting Started
1. **First Visit**: The app will automatically create the database and default rooms
2. **Dashboard**: View overview of all rooms and current status
3. **Room Detail**: Click on any room to see detailed information and upload photos

### Daily Routine
1. **Photo Upload**: Take a photo of a room and upload it via the room's page
2. **AI Analysis**: The app will automatically grade cleanliness (1-10) and generate tasks
3. **Task Completion**: Check off completed tasks from the generated todo list
4. **Progress Tracking**: View your progress over time with charts and history

### Features for ADHD Users
- **One Upload Per Day**: Prevents overwhelm by limiting uploads to one per room per day
- **Visual Feedback**: Color-coded progress bars and status indicators
- **Streak Tracking**: Motivational streak counter for consistent usage
- **Simple Interface**: Clean, distraction-free design
- **Immediate Feedback**: Instant grading and task generation after upload

## File Structure

```
House/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── templates/            # HTML templates
│   ├── dashboard.html    # Main dashboard page
│   └── room_detail.html  # Individual room page
├── static/               # Static files
│   └── uploads/          # Uploaded photos
└── house_cleaning.db     # SQLite database (created automatically)
```

## Configuration

### Grok API Integration
The app now includes **full Grok API integration** for intelligent photo analysis! 

**Features:**
- **Real-time image analysis** - Upload photos and get instant cleanliness grades (1-10)
- **AI-generated to-do lists** - Grok analyzes your photos and creates specific cleaning tasks
- **Smart task detection** - Identifies clutter, dirty surfaces, items to organize, and more
- **Fallback system** - If API is unavailable, falls back to intelligent random generation

**Setup:**
1. Your Grok API key is already configured in `app.py`
2. The app automatically analyzes uploaded photos using Grok's vision capabilities
3. No additional setup required - just upload photos and get AI-powered insights!

**How it works:**
1. Upload a photo of any room
2. Grok API analyzes the image for cleanliness issues
3. Returns a grade (1-10) and specific cleaning tasks
4. Tasks are displayed as interactive checkboxes
5. Progress is tracked over time with charts and history

**Example tasks generated:**
- "Wipe down kitchen counters"
- "Organize items on the dining table"
- "Sweep the living room floor"
- "Put away clothes on the bed"
- "Clean the bathroom sink"

### Customization
- **Rooms**: Add or modify rooms in the `init_db()` function
- **Quotes**: Update motivational quotes in the `get_motivational_quote()` function
- **Styling**: Modify CSS in the HTML templates
- **Features**: Extend functionality by adding new routes and templates

## Troubleshooting

### Common Issues

**Port Already in Use**
```bash
# Change the port in app.py
app.run(debug=True, host='0.0.0.0', port=5001)  # or any available port
```

**Permission Errors**
- Ensure the `static/uploads/` directory is writable
- Run the application with appropriate permissions

**Database Issues**
- Delete `house_cleaning.db` to reset the database
- The app will recreate it on next startup

### Support
For issues or questions:
1. Check the console output for error messages
2. Ensure all dependencies are installed correctly
3. Verify file permissions for uploads directory

## Development

### Adding New Features
1. **New Routes**: Add routes in `app.py`
2. **New Templates**: Create HTML files in `templates/`
3. **Database Changes**: Modify the `init_db()` function
4. **Styling**: Update CSS in the template files

### Testing
- Test photo uploads with various image formats
- Verify streak counting functionality
- Check chart rendering with different data sets
- Test responsive design on different screen sizes

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests. 