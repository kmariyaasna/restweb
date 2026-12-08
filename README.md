# Ex.05 Complex Problem: Restaurant Website
## Date:8.12.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
    <head>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
       <div class="header">
        <a href="Home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact us</a>
       </div>
        <h1 align="center">SEA KING</h1>
        <h2 align="center">"Straight off the plate"</h2>
        <p align="center"> "Dive into deliciousness"</p>
        <footer> &copy; Mariya Asna (26018761)</footer>
    </body>
</html>
```
```
home.css
body{
    background-color: rgb(55, 33, 3);
    background-image: url("hotel1.jpg");
    background-size: 1920px 1080px;
h1{
   color:orchid;
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:20px;
   font-weight:790;
   margin-bottom:0px;
}

.header{
    background-color:palegreen;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
h2{
    font-style:arial;
    color:plum;
    font-weight:40px;
    font-size:20px;
    margin-top:0px;
    right:90px;
    margin-left:20px;
}
p{
    font-style:italic;
    font-size:small;
    color:burlywood;
    font-weight:90px;
    font-size:50px;
}

footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
}
```
```
menu.html
<html>
    <head>
        <link href="menu.css" rel="stylesheet" align="">
    </head>
    <body>
        <div class="header">
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact us</a>
       </div>
        <div class="lupin">
            <div class="menu">
               <img src="p.png">
               <h1> PRAWNS</h1>
               <p>RS 120</p>
            </div>
            <div class="menu">
               <img src="Lob.png">
               <h1>LOBSTER</h1>
               <p>RS 460</p>  
            </div>
            <div class="menu">
                <img src="TFF.png">
                <h1>FISH FRY</h1>
                <p>RS 180</p>
            </div>
            <div class="menu">
                <img src="CL.png">
                <h1>CHICKEN LOLLIPOP</h1>
                <p>RS 60</p>
            </div>
            <div class="menu">
                <img src="FM.png">
                <h1>FISH MEALS</h1>
                <p>RS 60</p>
            </div>
            <div class="menu">
                <img src="puttu.png">
                <h1>PUTTU</h1>
                <p>RS 50</p>
            </div>
            <div class="menu">
                <img src="FF.png">
                <h1>FISH FRY</h1>
                <p>RS 150</p>
            </div>
            <div class="menu">
                <img src="Neethili.png">
                <h1>NEETHILI</h1>
                <p>RS 80</p>
            </div>
            <div class="menu">
                <img src="mojito.jpg">
                <h1>MOJITO</h1>
                <p>RS 120</p>
            </div>
            <div class="menu">
                <img src="namma shop special.jpg">
                <h1>NAMMA SHOP SPECIAL</h1>
                <p>RS 250</p>
            </div>
            <div class="menu">
                <img src="brownie.jpg">
                <h1>BROWNIE</h1>
                <p>RS 50</p>
            </div>
            <div class="menu">
                <img src="strawberry.jpg">
                <h1>STRAWBERRY MILKSHAKE</h1>
                <p>RS 150</p>
            </div>
        </div>
        <footer>&copy; Mariya Asna(26018761)</footer>
    </body>
</html>
```
```
menu.css
body{
    background-color:chocolate;
    background-image: url("menu.jpg");

.header{
    background-color:powderblue;
    position:fixed;
    top:10px;
    right:0;
    width:390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.lupin{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:20px;
    flex-wrap:wrap;
}
.menu{
    display:flex;
    justify-content : center;
    text-align:center;
    background-color:palevioletred;
    border-radius:10px;
    gap:18px;
    padding:70px;
    width:190px;
    flex-direction:column;
    
}  
h1{
    font-style:italic;
    font-size:medium;
    text-align:center;
    color:rgb(22, 20, 20)
}  
 
.menu img{
    width:190px;
    height:190px;
    border-radius:8px;
    justify-content:center;
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:mediumvioletred;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
}
```
```
admin.html
<html>
    <head>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact us</a>
       </div>
       <h1>ADMINISTRATION</h1>
       <div class="admin">
          <div class="people">
            <img src="asna.png">
            <h1>ASNA</h1>
            <p>CEO</p>
          </div>
          <div class="people">
            <img src="jimin.png">
            <h1> JIMIN </h1>
            <p> MANAGER</p>
          </div>
          <div class="people">
            <img src="sam.png">
            <h1>SAM</h1>
            <p>RECEPTIONIST</p>  
          </div>
          <div class="people">
            <img src="lisa.png">
            <h1>LISA</h1>
            <p>BAKER</p>
          </div>
        </div>
       <footer>&copy; Mariya Asna(26018761)</footer>
    </body>
</html>
```
```
admin.css
body{
    
    background-color:bisque;
    
h1{
    font-style:italic;
    font-weight:790;
    font-size:90px;
    margin-top:40px;
    margin-left:0px;
    color:rgb(166, 114, 54);
}    
}
.header{
    background-color:darkcyan;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.admin{
    display:flex;
    flex-direction:row;
    justify-content:center;
    align-items:center;
    gap:30px;
    flex-wrap:nowwrap;
    margin-top:100px;
}
.people{
    display:flex;
    text-align:center;
    align-items:center;
    flex-direction:column;
    
 
h1{
    font-style:italic;
    font-size:larger;
    text-align:center;
    color:black
   
}    
}
.people img{
    height:250px;
    width: 300px;
    object-fit:cover;
    object-position:top;
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
```
```
contact.html
<html>
    <head>
        <link href="contact.css" rel="stylesheet">
    </head>
        <body>
        <div class="header">
        <a href="Home.html">Home</a>
        <a href="Menu.html">Menu</a>
        <a href="Admin.html">Administration</a>
        <a href="Contact.html">Contact us</a>
       </div>
            <h1>CONTACT US</h1>
            <BR>
            <BR>
        <div class="c">

            <h1>VISIT US @:</h1>
            <BR>
            <P>MGR STREET ,Kancheepuram-600022</P>
            <h1>PHONE:</h1>
            <BR>
            <P>9976230918</P>
            <h1>EMAIL:</h1>
            <BR>
            <P>Fish@gmail.COM</P>
        </div>    
            <footer>&copy; Mariya Asna(26018761)</footer>
        </body>
</html>
```
```
contact.css
body{
    background-color:darkcyan;
    margin:0;
    padding:0;
    text-align:center;
    h1{
    font-style:bold;
    font-size:45px;
    margin:15px;
    margin-left:0px;
    color:navajowhite;
    }
}
.header{
    background-color:orange;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.c{
    h1{
        color:rosybrown;
        font-size:medium;
        font-size:50px;
    }
    p{
        color:skyblue;
        font-size:medium;
        font-size:30px;
    }
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:aqua;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}

```
## OUTPUT:
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
