Welcome to the ToDo wiki!
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        .navbar {
            background-color: black;
            color: aliceblue;
            border-radius: 23px;
        }

        .navbar li {
            float: left;
            list-style: none;
            margin: 13px 20px;

        }

        .navbar ul {
            overflow: auto;
        }

        .navbar li a {
            padding: 3px.3px;
            text-decoration: none;
            color: white;
        }
         
        .navbae select{
            margin: 2px 2px 2px 2px;
        }
        .navbar search{
            margin: 2px 2px 2px 2px;
        }

        .navbar input {
            border: 2px solid black;
            border-radius: 10px;
            padding: 2px 2px 2px 2px;
            margin: 3px 3px 3px 3px;
        }
    </style>
</head>

<body>
    <header>
        <nav class="navbar">
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">Service</a></li>
                <li><a href="#">About</a></li>
                <li><a href="#">Remainder</a></li>
                <li><a href="#">Contact us</a>
                    <li><a href="#">List</a></li>
                <li>
                    <div class="list">
                        <input type="text" name="select" id="select" placeholder="Select the List Type">
                    </div>
                    <li><a href="#">Date</a></li>
                    <li><a href="#">Task List</a></li>
                    <div class="search"><input type="text id="search" placeholder="Search Date wise Task"></div>
            </ul>

        </nav>
    </header>
</body>

</html>
