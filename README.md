# Flask REST API with SQLAlchemy

A simple REST API built with Flask and SQLAlchemy for managing products. This API provides full CRUD operations for product management with SQLite database storage.

## Features

- Create, read, update, and delete products
- SQLite database with SQLAlchemy ORM
- JSON serialization with Marshmallow
- Error handling for duplicate product names
- RESTful API design

## Requirements

- Python 3.12+
- pipenv (for dependency management)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Rest-API-With-Flask-and-SQLAlchemy
```

2. Install dependencies using pipenv:
```bash
pipenv install
```

3. Activate the virtual environment:
```bash
pipenv shell
```

## Running the Application

Start the Flask development server:
```bash
python app.py
```

The API will be available at `http://localhost:5000`

## API Endpoints

### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/product` | Get all products |
| GET | `/product/<id>` | Get a specific product |
| POST | `/product` | Create a new product |
| PUT | `/product/<id>` | Update a product |
| DELETE | `/product/<id>` | Delete a product |

## Usage Examples

### Create a Product
```bash
curl -X POST http://localhost:5000/product \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "description": "Gaming laptop",
    "price": 999.99,
    "qty": 10
  }'
```

### Get All Products
```bash
curl http://localhost:5000/product
```

### Get Single Product
```bash
curl http://localhost:5000/product/1
```

### Update a Product
```bash
curl -X PUT http://localhost:5000/product/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Laptop",
    "description": "Updated gaming laptop",
    "price": 1099.99,
    "qty": 5
  }'
```

### Delete a Product
```bash
curl -X DELETE http://localhost:5000/product/1
```

## Data Model

### Product
- `id` (Integer, Primary Key)
- `name` (String, Unique, Max 100 characters)
- `description` (String, Max 200 characters)
- `price` (Float)
- `qty` (Integer)

## Dependencies

- **Flask**: Web framework
- **Flask-SQLAlchemy**: SQLAlchemy integration for Flask
- **Flask-Marshmallow**: Marshmallow integration for Flask
- **marshmallow-sqlalchemy**: SQLAlchemy integration for Marshmallow

## Database

The application uses SQLite database (`db.sqlite`) which is automatically created when you first run the application.

## Error Handling

- Returns 400 error for duplicate product names
- Proper JSON error responses
- Database rollback on integrity errors