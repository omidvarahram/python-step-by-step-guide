← [back to index page](../index.md)
# 2.6 Working with APIs

## Overview
APIs (Application Programming Interfaces) enable programs to communicate with each other. REST APIs are a common standard used for data exchange over HTTP. Python provides libraries like `requests` to interact with APIs effortlessly.

### Learning Objectives
By the end of this section, you will:
- Understand the basics of REST APIs and how they work.
- Use the `requests` library to interact with APIs.
- Parse JSON data from API responses.

---

## Basics of REST APIs

### Key Concepts
1. **Endpoint**: A specific URL where an API can be accessed (e.g., `https://api.example.com/users`).
2. **HTTP Methods**:
   - `GET`: Retrieve data from the server.
   - `POST`: Send data to the server.
   - `PUT`: Update existing data on the server.
   - `DELETE`: Remove data from the server.
3. **Status Codes**:
   - `200 OK`: Successful request.
   - `201 Created`: Successful creation of a resource.
   - `404 Not Found`: Resource not found.
   - `500 Internal Server Error`: Server-side issue.

### Anatomy of an API Request
- **Base URL**: The main address (e.g., `https://api.openweathermap.org`).
- **Path**: Specifies the resource (e.g., `/data/2.5/weather`).
- **Query Parameters**: Key-value pairs sent in the URL (e.g., `?q=London&appid=your_api_key`).

---

## Using Python’s `requests` Library

### 1. Installing the Library
- Install the `requests` library using pip:
   ```
   pip install requests
   ```

### 2. Making GET Requests
- Example: Fetch data from a public API.
   ```
   import requests

   response = requests.get("https://jsonplaceholder.typicode.com/posts/1")
   print(response.status_code)  # Output: 200
   print(response.json())       # Output: JSON response as a dictionary
   ```

### 3. Handling POST Requests
- Example: Send data to an API.
   ```
   url = "https://jsonplaceholder.typicode.com/posts"
   payload = {
       "title": "foo",
       "body": "bar",
       "userId": 1
   }
   response = requests.post(url, json=payload)
   print(response.status_code)  # Output: 201
   print(response.json())       # Output: Created resource details
   ```

### 4. Working with Headers
- Example: Include headers in requests.
   ```
   url = "https://api.example.com/resource"
   headers = {
       "Authorization": "Bearer your_token",
       "Content-Type": "application/json"
   }
   response = requests.get(url, headers=headers)
   print(response.status_code)
   ```

---

## Parsing JSON Data
- API responses often return data in JSON format.
- Use the `.json()` method to parse the response.
   ```
   import requests

   response = requests.get("https://jsonplaceholder.typicode.com/users")
   users = response.json()

   # Extracting specific fields
   for user in users:
       print(f"Name: {user['name']}, Email: {user['email']}")
   ```

---

## Example Exercise
**Objective**: Fetch weather data for a city using the OpenWeatherMap API.

1. **Steps**:
   - Sign up at [OpenWeatherMap](https://openweathermap.org/) to get an API key.
   - Use the `/data/2.5/weather` endpoint to fetch weather information.

2. **Example Code**:
   ```
   import requests

   # Replace 'your_api_key' with your actual API key
   api_key = "your_api_key"
   city = "London"
   url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}"

   response = requests.get(url)
   if response.status_code == 200:
       data = response.json()
       print(f"Weather in {city}: {data['weather'][0]['description']}")
       print(f"Temperature: {data['main']['temp']}°K")
   else:
       print(f"Error: {response.status_code}")
   ```

---

## Error Handling in API Calls
- Check the status code of the response.
- Use `try-except` blocks to handle exceptions.
   ```
   import requests

   url = "https://api.example.com/resource"
   try:
       response = requests.get(url, timeout=5)
       response.raise_for_status()  # Raise HTTPError for bad responses
       print(response.json())
   except requests.exceptions.RequestException as e:
       print(f"An error occurred: {e}")
   ```

---

## Additional Resources
1. [Python Requests Documentation](https://docs.python-requests.org/en/master/)
2. [REST API Tutorial](https://restfulapi.net/)
3. [Public APIs](https://public-apis.io/) – A collection of free APIs to practice with.

---

## Key Takeaways
- REST APIs are a standard way for applications to exchange data over HTTP.
- The `requests` library simplifies making API calls in Python.
- Always validate responses and handle errors when working with APIs.

---

## Practice Challenge
**Task**: Write a Python program to:
1. Fetch a random joke from the [Official Joke API](https://official-joke-api.appspot.com/).
2. Display the setup and punchline to the user.

**Hint**:
- Use the `/random_joke` endpoint from the API.

**Example Code**:
```
import requests

url = "https://official-joke-api.appspot.com/random_joke"
response = requests.get(url)

if response.status_code == 200:
    joke = response.json()
    print(f"Setup: {joke['setup']}")
    print(f"Punchline: {joke['punchline']}")
else:
    print("Failed to fetch a joke!")
```
Good luck!


← [back to index page](../index.md)