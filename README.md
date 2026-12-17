<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Grand Palace | Menu</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  background:#100e0b;
  color:#fff;
  font-family:Arial,sans-serif;
}
header{
  padding:25px 7%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #403321;
}
</style>

<header>
<h2>🎓 Student Management System</h2>
<p>Manage your student records easily</p>
</header>

<div class="container">

<div class="stats">
<div class="card">
<h3>Total Students</h3>
<div class="stat" id="total">0</div>
</div>
<div class="card">
<h3>Active Students</h3>
<div class="stat" id="active">0</div>
</div>
<div class="card">
<h3>Total Courses</h3>
<div class="stat" id="courses">0</div>
</div>
</div>

<div class="card">
<h3 id="formTitle">Add New Student</h3>

<form id="studentForm">
<input type="hidden" id="editId">

<input id="name" placeholder="Student Name" required>
<input id="roll" placeholder="Roll Number" required>
<input id="email" type="email" placeholder="Email" required>

<select id="course" required>
<option value="">Select Course</option>
<option>BCA</option>
<option>B.Sc</option>
<option>B.Com</option>
<option>BA</option>
<option>B.Tech</option>
<option>MCA</option>
</select>

<select id="status">
<option>Active</option>
<option>Inactive</option>
</select>

<button type="submit" id="submitBtn">Add Student</button>
</form>
</div>

<div class="card">
<h3>Student Records</h3>
<input class="search" id="search"
placeholder="Search by name, roll number or course..."
oninput="displayStudents()">

<div class="table-wrap">
<table>
<thead>
<tr>
<th>Roll No</th>
<th>Name</th>
<th>Email</th>
<th>Course</th>
<th>Status</th>
<th>Actions</th>
</tr>
</thead>
<tbody id="studentList"></tbody>
</table>
</div>
</div>
</div>

<script>
let students = JSON.parse(
localStorage.getItem("students") || "[]"
);

const form = document.getElementById("studentForm");

function save(){
localStorage.setItem("students",JSON.stringify(students));
displayStudents();
}

form.addEventListener("submit",function(e){
e.preventDefault();

let id=document.getElementById("editId").value;

let student={
roll:document.getElementById("roll").value,
name:document.getElementById("name").value,
email:document.getElementById("email").value,
course:document.getElementById("course").value,
status:document.getElementById("status").value
};

if(id){
let index=students.findIndex(s=>s.id==id);
if(index!==-1) students[index]={...student,id:Number(id)};
}else{
if(students.some(s=>s.roll===student.roll)){
alert("Roll number already exists!");
return;
}
student.id=Date.now();
students.push(student);
}

form.reset();
document.getElementById("editId").value="";
document.getElementById("formTitle").innerText="Add New Student";
document.getElementById("submitBtn").innerText="Add Student";
save();
});

function displayStudents(){
let list=document.getElementById("studentList");
let search=document.getElementById("search").value.toLowerCase();

let filtered=students.filter(s=>
s.name.toLowerCase().includes(search)||
s.roll.toLowerCase().includes(search)||
s.course.toLowerCase().includes(search)
);

list.innerHTML="";

filtered.forEach(s=>{
let row=document.createElement("tr");

[s.roll,s.name,s.email,s.course,s.status].forEach(value=>{
let cell=document.createElement("td");
cell.textContent=value;
row.appendChild(cell);
});

let actions=document.createElement("td");

let edit=document.createElement("button");
edit.textContent="Edit";
edit.className="edit";
edit.onclick=()=>editStudent(s.id);

let del=document.createElement("button");
del.textContent="Delete";
del.className="delete";
del.onclick=()=>deleteStudent(s.id);

actions.append(edit,del);
row.appendChild(actions);
list.appendChild(row);
});

document.getElementById("total").innerText=students.length;
document.getElementById("active").innerText=
students.filter(s=>s.status==="Active").length;
document.getElementById("courses").innerText=
new Set(students.map(s=>s.course)).size;
}

function editStudent(id){
let s=students.find(s=>s.id===id);
if(!s)return;

document.getElementById("editId").value=s.id;
document.getElementById("name").value=s.name;
document.getElementById("roll").value=s.roll;
document.getElementById("email").value=s.email;
document.getElementById("course").value=s.course;
document.getElementById("status").value=s.status;

document.getElementById("formTitle").innerText="Edit Student";
document.getElementById("submitBtn").innerText="Update Student";

window.scrollTo({top:0,behavior:"smooth"});
}

function deleteStudent(id){
if(confirm("Are you sure you want to delete this student?")){
students=students.filter(s=>s.id!==id);
save();
}
}

displayStudents();
</script>

</body>
</html>
