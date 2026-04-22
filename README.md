# wb3
 Develop and demonstrate a simple monolithic application model using Python or Flask


from flask import Flask, request, jsonify

app = Flask(__name__)
students = {}
next_id = 1

@app.route('/students', methods=['GET'])
def get_students():
    return jsonify(list(students.values()))

@app.route('/students', methods=['POST'])
def add_student():
    global next_id
    data = request.get_json()
    student = {'id': next_id, 'name': data['name'], 'roll': data['roll']}
    students[next_id] = student
    next_id += 1
    return jsonify(student), 201

@app.route('/students/<int:sid>', methods=['DELETE'])
def delete_student(sid):
    students.pop(sid, None)
    return jsonify({'msg': 'Deleted'})

if __name__ == '__main__':
    app.run(debug=True)



pip install flask
python app.py

# Add a student
curl -X POST http://localhost:5000/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","roll":"CS001"}'

# List all students
curl http://localhost:5000/students






---

## **Aim**

To develop and demonstrate a simple **monolithic application model** using Python Flask by implementing a Student CRUD REST API.

---

## **Theory (Monolithic Architecture)**

A **monolithic application** is a software design where:

* UI (routes)
* Business logic
* Data handling

are all combined into a **single application unit**.

👉 Everything runs in one codebase and one server.

---

## **Procedure**

### **Step 1: Install Flask**

```bash id="flask1"
pip install flask
```

---

### **Step 2: Create Flask Application (`app.py`)**

This is a simple **Student Management System**.

```python id="flask_app"
from flask import Flask, request, jsonify

app = Flask(__name__)

students = {}   # stores student data
next_id = 1     # auto-increment ID

# GET all students
@app.route('/students', methods=['GET'])
def get_students():
    return jsonify(list(students.values()))

# POST - add new student
@app.route('/students', methods=['POST'])
def add_student():
    global next_id
    data = request.get_json()

    student = {
        'id': next_id,
        'name': data['name'],
        'roll': data['roll']
    }

    students[next_id] = student
    next_id += 1

    return jsonify(student), 201

# DELETE student
@app.route('/students/<int:sid>', methods=['DELETE'])
def delete_student(sid):
    students.pop(sid, None)
    return jsonify({'msg': 'Deleted'})

if __name__ == '__main__':
    app.run(debug=True)
```

---

### **Step 3: Run the Application**

```bash id="run_flask"
python app.py
```

---

### **Step 4: Test the API**

#### ➤ Add Student

```bash id="add_student"
curl -X POST http://localhost:5000/students \
-H "Content-Type: application/json" \
-d '{"name":"Alice","roll":"CS001"}'
```

#### ➤ Get All Students

```bash id="get_students"
curl http://localhost:5000/students
```

#### ➤ Delete Student

```bash id="delete_student"
curl -X DELETE http://localhost:5000/students/1
```

---

## **Result**

A simple **monolithic Flask application** was successfully developed and tested. It supports adding, viewing, and deleting student records using REST API endpoints in a single integrated system.


    
