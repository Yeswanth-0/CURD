# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 15 Oct 2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
## edit.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Edit Student</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f0f4f8;
            padding: 50px;
        }
        input {
            padding: 10px;
            margin: 10px;
        }
        button {
            background: green;
            color: white;
            padding: 10px 20px;
            border: none;
        }
    </style>
</head>
<body>

    <h1>Update Student Details</h1>

    <form method="POST">
        {% csrf_token %}

        <input type="text" name="name"
               value="{{ student.name }}" required>

        <input type="email" name="email"
               value="{{ student.email }}" required>

        <button type="submit">Update</button>
    </form>

    <br>

    <a href="{% url 'home' %}">Back to Home</a>

</body>
</html>
```
## index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
    <style>
        body {
            font-family: Arial;
            background: #f0f4f8;
            text-align: center;
            padding: 30px;
        }
        h1 {
            color: #17365d;
        }
        input {
            padding: 10px;
            margin: 5px;
        }
        button {
            padding: 10px 15px;
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }
        table {
            width: 80%;
            margin: 30px auto;
            border-collapse: collapse;
            background: white;
        }
        th, td {
            border: 1px solid #ccc;
            padding: 12px;
        }
        th {
            background: #17365d;
            color: white;
        }
        a {
            color: blue;
        }
        .delete {
            background: red;
        }
    </style>
</head>
<body>

    <h1>Student Management System</h1>

    <h2>Add Student</h2>

    <form method="POST" action="{% url 'add' %}">
        {% csrf_token %}
        <input type="text" name="name"
               placeholder="Student Name" required>
        <input type="email" name="email"
               placeholder="Email Address" required>
        <button type="submit">Add Student</button>
    </form>

    <h2>Student Records</h2>

    <table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Actions</th>
        </tr>

        {% for student in students %}
        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.email }}</td>
            <td>
                <a href="{% url 'update' student.id %}">
                    Edit
                </a>

                <form method="POST"
                      action="{% url 'delete' student.id %}"
                      style="display:inline;">
                    {% csrf_token %}
                    <button class="delete" type="submit">
                        Delete
                    </button>
                </form>
            </td>
        </tr>
        {% empty %}
        <tr>
            <td colspan="4">No student records</td>
        </tr>
        {% endfor %}
    </table>

</body>
</html>
```
## OUTPUT

![alt text](<Screenshot 2026-12-10 102547.png>)

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


