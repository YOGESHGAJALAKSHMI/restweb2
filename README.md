# Ex.05 Complex Problem: Restaurant Website
## Date: 04-12-2026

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
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1>THE DREAMY TABLE</h1>
       <h2>"TASTE THE ART OF HAPPINESS"</h2>
       <p align="center"> "ESCAPE THE ORDINARY,TASTE THE EXTRAORDINARY"</p>
     <div class="YOGESH">
       <img src="1.jpeg" width="400" height="200">
       <img src="2.jpeg" width="400" height="200">
       <img src="3.jpeg" width="400" height="200">
     </div>
     <footer>
       &copy; YOGESH M (26010711)
   </footer>
    </body>
</html>

home.css

body{
    background-color: rgb(6, 63, 27);
    background-image: url("bgg.jpeg");
    background-size: 1920px 1080px;
    


h1{
   color:rgb(9, 7, 5);
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:20px;
   font-weight:790;
   margin-bottom:0px;
}

.header{
    background-color:rgb(222, 215, 81);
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
    color:rgb(6, 6, 6);
    font-weight:40px;
    font-size:20px;
    margin-top:0px;
    right:90px;
    margin-left:20px;
}
p{
    font-style:italic;
    font-size:small;
    color:rgb(13, 8, 3);
    font-weight:90px;
    font-size:50px;
}
.dinesh{
    justify-content:center;
    display:flex;
    align-items:center;
    gap:70px;

}
.dinesh img{
    width:450px;
    height:350px;
}
footer{
    color:rgb(21, 5, 5);
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(19, 114, 135);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
}

admin.html

<html>
    <head>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1>ADMINISTRATION</h1>
       <div class="admin">
          <div class="people">
            <img src="yogeshimg.jpeg">
            <h1>YOGESH M</h1>
            <p>CEO</p>
          </div>
          <div class="people">
            <img src="pugalimg.jpeg">
            <h1> MS PUGAL</h1>
            <p> MANAGER</p>
          </div>
          <div class="people">
            <img src="jaiimg.jpeg">
        
            <h1> JAI</h1>
            <p>BARISTA</p>  
          </div>
          <div class="people">
            <img src="lokiimg.jpeg">
            <h1> LOKI</h1>
            <p>BAKER</p>
          </div>




       </div>
       <footer>
       © YOGESH M (26010711)
</footer>
    </body>
</html>

admin.css

body{
    background-image:url("fwad images3.jpg");
    background-color:rgb(224, 143, 3);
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
    background-color:rgb(142, 168, 168);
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
    justify-content:center;
    align-items:center;
    gap:20px;
    display:flex;
    flex-wrap:wrap;
    margin-top:100px;
}
.people{
    display:flex;
    text-align:center;
    align-items:center;
    height:390px;
    background-color:rgb(170, 108, 32);
    gap:20px;
    padding:20px;
    width:190px;
    flex-direction:column;
    border-radius:8px;
 
h1{
    
    font-style:italic;
    font-size:larger;
    text-align:center;
    color:black
   
}    
}
.people img{
    height:200px;
    width: 200px;
    justify-content:center;
    border-radius:8px;
    align-items:center;
    justify-content:center;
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
     
contact.html

<html>
    <head>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </div>
            <h1>CONTACT US</h1>
            <BR>
            <BR>
        <div class="c">

          <h1>VISIT US @:
            </h1>
            <BR>
            <P>292/1 Anna Nagar ,CHENNAI-600022</P>
            <h1>PHONE:</h1>
            <BR>
            <P>9998887771</P>
            <h1>EMAIL:
            </H1>
            <BR>
            <P>ABC@GMAIL.COM</P>
        </div>    
        <footer>
            &copy;    YOGESH M (26010711)
        </footer>
    </body>
</html>

contact.css
body{
    background-image:url("fwad images3.jpg");


    background-color:rgb(177, 129, 33);
    h1 a{
        font-style:italic;
        font-weight:790;
    font-size:90px;
    margin-top:48px;
    margin-left:0px;
    color:rgb(223, 197, 166);
    }
}
.header{
    background-color:rgb(142, 168, 168);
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
        color:rgb(229, 152, 58);
        font-size:larger;
        font-size:50px;
    }
    p{
        color:rgb(224, 232, 235);
        font-size:medium;
        font-size:30px;
    }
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

menu.html

<html>
    <head>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
        <h1>MENU</h1>
        <div class="lupin">
            <div class="menu">
            <img src="coffe.jpeg">
            <h1> COFFEE</h1>
            <p>120 RS</p>
            </div>
            <div class="menu">
            <img src="bunbutter.jpeg">
            <h1>BUN BUTTER JAM</h1>
            <p>60 RS</p>  
            </div>
            <div class="menu">
                <img src="cake.jpeg">
                <h1>CAKE</h1>
                <p>180 RS</p>

            </div>
            <div class="menu">
                <img src="cookie.jpeg">
                <h1>COOKIES</h1>
                <p>60 RS</p>
            </div>

           
        </div>
         <footer>
       &copy; YOGESH M (26010711)
        </footer>
    </body>
</html>

menu.css

body{
    background-image:url("fwad images3.jpg");
    background-color:rgb(68, 37, 9);
h1{
    color:rgb(237, 130, 7);
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:27px;
   font-weight:790;
   margin-bottom:0px;
}    
}
.header{
    background-color:rgb(142, 168, 168);
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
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
    justify-content:center;
    text-align:center;
    background-color:rgb(255, 174, 75);
    border-radius:10px;
    gap:18px;
    padding:70px;
    width:190px;
    flex-direction:column;
    
  
h1{
    font-style:italic;
    font-size:medium;
    text-align:center;
    color:rgb(22, 20, 20)
}    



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
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}

```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.