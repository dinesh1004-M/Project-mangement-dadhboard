# Project-mangement-dadhboard
A web-based dashboard for managing GitHub projects, issues, and team progress.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Project Management Dashboard</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4f4f4;
    padding:20px;
}

.container{
    max-width:1000px;
    margin:auto;
}

h1{
    text-align:center;
    margin-bottom:20px;
}

.dashboard{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:15px;
    margin-bottom:20px;
}

.card{
    background:white;
    padding:20px;
    border-radius:10px;
    text-align:center;
    box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

.card h2{
    color:#333;
}

.card p{
    font-size:24px;
    font-weight:bold;
    color:#007bff;
}

.form-section{
    background:white;
    padding:20px;
    border-radius:10px;
    margin-bottom:20px;
}

input{
    width:100%;
    padding:10px;
    margin:10px 0;
}

button{
    padding:10px 20px;
    background:#007bff;
    color:white;
    border:none;
    cursor:pointer;
    border-radius:5px;
}

button:hover{
    background:#0056b3;
}

table{
    width:100%;
    background:white;
    border-collapse:collapse;
}

table th,
table td{
    padding:12px;
    border:1px solid #ddd;
    text-align:left;
}
</style>
</head>
<body>

<div class="container">

<h1>Project Management Dashboard</h1>

<div class="dashboard">
    <div class="card">
        <h2>Total Projects</h2>
        <p id="projectCount">0</p>
    </div>

    <div class="card">
        <h2>Completed</h2>
        <p id="completedCount">0</p>
    </div>

    <div class="card">
        <h2>Pending</h2>
        <p id="pendingCount">0</p>
    </div>
</div>

<div class="form-section">
    <h2>Add Project</h2>

    <input type="text" id="projectName" placeholder="Project Name">

    <input type="text" id="projectManager" placeholder="Project Manager">

    <button onclick="addProject()">Add Project</button>
</div>

<table>
<thead>
<tr>
    <th>Project</th>
    <th>Manager</th>
    <th>Status</th>
    <th>Action</th>
</tr>
</thead>

<tbody id="projectTable">
</tbody>
</table>

</div>

<script>
let projects = [];

function addProject() {

    const name =
    document.getElementById("projectName").value;

    const manager =
    document.getElementById("projectManager").value;

    if(name === "" || manager === ""){
        alert("Enter all details");
        return;
    }

    projects.push({
        name,
        manager,
        status:"Pending"
    });

    document.getElementById("projectName").value="";
    document.getElementById("projectManager").value="";

    renderProjects();
}

function renderProjects(){

    const table =
    document.getElementById("projectTable");

    table.innerHTML="";

    let completed=0;

    projects.forEach((project,index)=>{

        if(project.status==="Completed")
        completed++;

        table.innerHTML += `
        <tr>
            <td>${project.name}</td>
            <td>${project.manager}</td>
            <td>${project.status}</td>
            <td>
                <button onclick="completeProject(${index})">
                    Complete
                </button>
            </td>
        </tr>
        `;
    });

    document.getElementById("projectCount").innerText =
    projects.length;

    document.getElementById("completedCount").innerText =
    completed;

    document.getElementById("pendingCount").innerText =
    projects.length - completed;
}

function completeProject(index){
    projects[index].status="Completed";
    renderProjects();
}
</script>

</body>
</html>
