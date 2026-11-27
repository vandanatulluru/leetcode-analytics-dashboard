# LeetMetric – LeetCode Analytics Dashboard

LeetMetric is a web-based dashboard that allows users to enter their LeetCode username and view their coding statistics in a simple and interactive interface.

## Features

- Fetches LeetCode profile statistics using a REST API
- Displays total problems solved
- Shows Easy, Medium, and Hard problem progress
- Displays LeetCode ranking and acceptance rate
- Shows contest rating and contest rank
- Displays reputation and badge information
- Shows programming languages used
- Displays recent submissions
- Handles invalid usernames and API errors
- Handles API rate-limit scenarios
- Responsive design for different screen sizes

## Technologies Used

- **HTML5** – Structure of the dashboard
- **CSS3** – Styling, responsive layout, and progress indicators
- **JavaScript** – API integration, data processing, validation, and dynamic DOM rendering
- **REST API** – Fetching LeetCode profile and coding statistics
- **Git/GitHub** – Version control and project hosting

## How It Works

1. Enter a valid LeetCode username.
2. Click **Fetch Stats**.
3. JavaScript sends a request to the LeetCode API.
4. The API response is processed and normalized.
5. The dashboard dynamically displays the user's coding statistics.
6. If the username is invalid or the API fails, an appropriate error message is displayed.

## API Integration

The application uses the following API service:

`https://alfa-leetcode-api.onrender.com`

The application retrieves profile information and processes the response before displaying it on the dashboard.

## Error Handling

The application includes handling for:

- Empty usernames
- Invalid or unavailable users
- API request failures
- Invalid API responses
- API rate limits
- Loading states while fetching data

## Project Structure

```text
LeetMetric/
│
├── index.html      # Main webpage structure
├── style.css       # Styling and responsive design
├── script.js       # API integration and dashboard logic
└── README.md       # Project documentation
```

## Key JavaScript Concepts Used

- DOM manipulation
- Event listeners
- `async/await`
- Fetch API
- REST API integration
- JSON data processing
- Input validation
- Error handling
- Dynamic HTML rendering
- Array and object manipulation
- Template literals

## Future Improvements

- Add a backend using Node.js and Express
- Store user search history using a SQL database
- Add charts for detailed coding analytics
- Add comparison between multiple LeetCode users
- Add dark/light mode
- Add authentication and user profiles

## Author

**Vandana Tulluru**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: https://github.com/vandanatulluru
