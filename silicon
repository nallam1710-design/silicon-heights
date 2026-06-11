<?php
session_start();

$db = new PDO("sqlite:silicon_heights.db");

$db->exec("
CREATE TABLE IF NOT EXISTS jobs(
id INTEGER PRIMARY KEY AUTOINCREMENT,
title TEXT,
company TEXT,
location TEXT,
experience TEXT
)
");

$adminUser = "muneeswar";
$adminPass = "NMunee@PV2026";

/* LOGIN */
if(isset($_POST['login']))
{
    if($_POST['username']==$adminUser &&
       $_POST['password']==$adminPass)
    {
        $_SESSION['admin']=1;
    }
    else
    {
        $msg="Invalid Login";
    }
}

/* LOGOUT */
if(isset($_GET['logout']))
{
    session_destroy();
    header("Location: ".$_SERVER['PHP_SELF']);
    exit;
}

/* ADD JOB */
if(isset($_POST['addjob']) && isset($_SESSION['admin']))
{
    $stmt=$db->prepare("
    INSERT INTO jobs
    (title,company,location,experience)
    VALUES(?,?,?,?)
    ");

    $stmt->execute([
        $_POST['title'],
        $_POST['company'],
        $_POST['location'],
        $_POST['experience']
    ]);
}
?>

<!DOCTYPE html>
<html>
<head>
<title>Silicon Heights</title>

<style>
body{
font-family:Arial;
background:#f4f6f9;
margin:0;
}

header{
background:#0A66C2;
color:white;
padding:20px;
text-align:center;
}

.container{
width:90%;
margin:auto;
padding:20px;
}

.card{
background:white;
padding:20px;
margin:15px 0;
border-radius:10px;
box-shadow:0 0 10px #ddd;
}

input{
width:100%;
padding:10px;
margin:5px 0;
}

button{
background:#14B8A6;
color:white;
padding:10px 20px;
border:none;
cursor:pointer;
}

table{
width:100%;
border-collapse:collapse;
}

th,td{
padding:10px;
border:1px solid #ccc;
}
</style>
</head>

<body>

<header>
<h1>Silicon Heights</h1>
<p>VLSI Jobs • Blog • Study Materials</p>
</header>

<div class="container">

<?php if(!isset($_SESSION['admin'])) { ?>

<div class="card">
<h2>Admin Login</h2>

<form method="post">
<input type="text" name="username" placeholder="Username">

<input type="password" name="password" placeholder="Password">

<button name="login">Login</button>
</form>

<?php if(isset($msg)) echo "<p>$msg</p>"; ?>
</div>

<?php } else { ?>

<div class="card">
<h2>Admin Dashboard</h2>

<a href="?logout=1">Logout</a>
</div>

<div class="card">
<h2>Add VLSI Job</h2>

<form method="post">

<input type="text"
name="title"
placeholder="Job Title">

<input type="text"
name="company"
placeholder="Company">

<input type="text"
name="location"
placeholder="Location">

<input type="text"
name="experience"
placeholder="Experience">

<button name="addjob">
Add Job
</button>

</form>
</div>

<?php } ?>

<div class="card">
<h2>Latest VLSI Jobs</h2>

<table>
<tr>
<th>Title</th>
<th>Company</th>
<th>Location</th>
<th>Experience</th>
</tr>

<?php

$res=$db->query("
SELECT * FROM jobs
ORDER BY id DESC
");

foreach($res as $row)
{
echo "<tr>
<td>{$row['title']}</td>
<td>{$row['company']}</td>
<td>{$row['location']}</td>
<td>{$row['experience']}</td>
</tr>";
}

?>

</table>
</div>

<div class="card">
<h2>Study Materials</h2>

<ul>
<li>DRC Basics</li>
<li>LVS Debugging</li>
<li>ERC Checks</li>
<li>Antenna Violations</li>
<li>Calibre Signoff Flow</li>
</ul>

</div>

<div class="card">
<h2>Blog</h2>

<p>Share Physical Verification, Physical Design, STA and DFT articles here.</p>
</div>

</div>

</body>
</html>
