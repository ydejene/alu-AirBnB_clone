# AirBnB Clone - Full-Stack Web Application

This project is a simplified clone of the AirBnB platform, built incrementally during the Enterprise Web Development module. It serves as a hands-on exercise to practice core software engineering skills, including object-oriented programming (OOP), unit testing, documentation, data persistence, API development, and front-end integration. The goal is to create a modular, scalable application that demonstrates best practices in full-stack development, from command-line tools to a deployable web app.

By the end, We'll have:
- A command interpreter (console) for managing data objects.
- Persistent storage (starting with JSON files, evolving to a database).
- A RESTful API for data interactions.
- A dynamic web frontend using HTML/CSS/JS.

This project emphasizes modularity (e.g., separating models from storage for easy swaps, like in cloud-native apps) and reliability through testing.

---

## Table of Contents

- [Installation](#installation)
- [How to Start and Use the Console](#how-to-start-and-use-the-console)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Installation

1. Clone the repository:
```bash
   git clone https://github.com/ydejene/alu-AirBnB_clone.git
```

2. Navigate to the project directory:
```bash
   cd alu-AirBnB_clone
```

3. (Optional) Set up a virtual environment (recommended for Python projects):
```bash
   python3 -m venv venv
   source venv/bin/activate
```

Install dependencies if added later (e.g., via `requirements.txt`).

---

## How to Start and Use the Console

The console is the entry point for interacting with data objects without a UI. It's built using Python's `cmd` module for a shell-like experience.

- Start the console:
```bash
   bash console.py
```

- Available commands (type `help` for details):
- `create <class>`: Create a new object (e.g., `create User`).
- `show <class> <id>`: Display an object.
- `destroy <class> <id>`: Delete an object.
- `all <class>`: List all objects of a class.
- `update <class> <id> <attribute> <value>`: Update an attribute.
- `quit` or `EOF`: Exit the console.

### Interactive Mode Example
```bash
$  bash console.py
   (hbnb) help
   
   Documented commands (type help <topic>):
   ========================================
   EOF  all  create  destroy  help  quit  show  update

   (hbnb) create User
   <user-id-generated>

   (hbnb) quit
$
```

### Non-Interactive Mode Example
```bash
$  echo "help" | ./console.py
   (hbnb)

   Documented commands (type help <topic>):
   ========================================
   EOF  all  create  destroy  help  quit  show  update

   (hbnb)
$
```

---

## Features

- **Data Models**: A `BaseModel` parent class handles common logic (UUID for unique IDs, timestamps for auditing). Child classes (e.g., `User`, `Place`, `City`) inherit and add specific attributes for reusability and DRY code.
- **Storage Engine**: Abstracts persistence—starts with JSON file storage (serialization: instance → dict → JSON) for simplicity, later switches to a database (e.g., MySQL via ORM) for scalability.
- **Serialization/Deserialization**: Converts objects to/from JSON for storage and API compatibility.
- **Unit Testing**: Comprehensive tests using `unittest` to validate models, storage, and console behavior.
- **Future Extensions**: RESTful API, static/dynamic web frontend, database integration.

---

## Tech Stack

- Python 3.8.5 (for backend logic and console).
- HTML/CSS/JavaScript (for frontend).
- Flask (lightweight web framework for API and templating).
- SQL/MySQL (for relational database storage).

---

## Project Structure
```
alu-AirBnB_clone/
├── console.py          # Command interpreter entry point
├── models/
│   ├── init.py     # Package initializer
│   ├── base_model.py   # Base class for all models
│   ├── user.py         # User model
│   ├── state.py        # State model
│   ├── city.py         # City model
│   ├── amenity.py      # Amenity model
│   ├── place.py        # Place model
│   ├── review.py       # Review model
│   └── engine/
│       ├── init.py
│       └── file_storage.py  # File-based storage engine
├── tests/
│   ├── test_models/
│   │   ├── test_base_model.py
│   │   ├── test_user.py
│   │   └── ... (tests for each model)
│   └── test_engine/
│       └── test_file_storage.py
├── scripts/
│   └── generate-authors.sh  # Utility for updating AUTHORS
├── AUTHORS             # List of contributors
├── LICENSE             # Project license (e.g., MIT)
├── .gitignore          # Git ignore file
└── README.md           # This file
```
--- 

## Contributing

Contributions are welcome! To get started:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes (`git commit -m 'Add YourFeature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a pull request.

Please ensure code follows pycodestyle, includes documentation, and passes unittests.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

For contributor details, see [AUTHORS](AUTHORS).