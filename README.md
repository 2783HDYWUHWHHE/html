<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WEB DEVELOPMENT</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <div class="container">
      <div class="parent">
        <div class="gradient"></div>
        <nav>
          <h1>LOGO</h1>
          <ul>
            <li><a href="">home</a></li>
            <li><a href="">about us</a></li>
            <li><a href="">contact us</a></li>
            <li><a href="">content</a></li>
            <li><a href="" id="sub">subscribe</a></li>
          </ul>
        </nav>
        <div class="main_content">
                <div class="left">
                        <h3>Web</h3>
                        <h1>Design & <br><span>Development</span> </h1>
                        <h2>Lorem ipsum</h2>
                        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolore, eveniet quam deserunt sit corrupti debitis consequuntur iure. Incidunt, ratione aspernatur.</p>
                        <button>READ MORE</button>

                </div>
                <div class="right">
                        <img src="c:\Users\ROG\Pictures\mushroom.png" alt="">
                </div>
        </div>
      </div>
    </div>
  </body>
</html>
@import url('path/to/your/styles.css');
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    text-decoration: none;
    border: none;
    outline: none;
    font-family: 'Poppins', sans-serif;
}

html {
    font-size: 62.5%;
}

body {
    width: 100%;
    height: 100vh;
    overflow-x: hidden;
    background: black;
    color: white;
}
header{
    margin-top: 20px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    padding: 1rem 9%;
    background-color: transparent;
    filter:drop-shadow(10px);
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 100;
}
.logo{
    font-size: 3rem;
    color: #b74b4b;
    font-weight: 800;
    cursor: pointer;
    transition: 0.5s ease;

}
.logo:hover{
    transform:scale(1.1);

}
nav a{
    font-size: 1.8rem;
    color: rgb(196, 35, 35);
    margin-left: 4rem;
    font-weight: 500;
    transition: 0.3s ease;
    border-bottom: 3px solid transparent;
}
nav a:hover,
nav a.achtive{
    color:#b74b4b;
    border-bottom: 3px solid #b74b4b;

}
@media(max-width:50px){
    nav{
        position:absolute;
        top: 100px;
        right: 0;
        width: 40%;
        border-left:3px solid #b74b4b;
        border-bottom:3px solid #b74b4b;
        border-bottom-left-radius :2rem;
        padding: 1rem solid;
        background-color: #161616;
        border: top 0.1re solid rgba(0,0,0,0.1);
    }
    nav a{
        display: block;

    }
    nav a{
        display:block;
        font-size: 2rem;
        margin: 3rem 0;
    }
    nav a:hover,
    nav a.achtve{
        padding: 1rem;
        border-radius: 0.5rem;
        border: bottom 0.5re solid #b74b4b;
    }
}
section{
    min-height: 100vh;
    padding:5rem 9% 5rem;
    gap: 8rem;
    background-color: black;
}
.home.home-content h1{
    font-size: 6rem;
    font-weight: 500;
    line-height: 1.3;

}
span{
    color: #b74b4b;
}
.home-content h3{
    font-size: 4rem;
    margin-bottom: 1rem;
    font-weight: 700;
}
.home-img{
    border-radius: 50%;
}
.home-img img{
    position: relative;
    width: 32vw;
    border-radius: 50%;
    box-shadow: 0 0 25px saddlebrown;
    cursor: pointer;
    transition: 0.2s linear;
}
.home-img img:hover{
    font-size: 1.8rem;
    font-weight: 500;
}
.social-icon a{
    display: inline-flex;
    justify-content: center;
    align-items: center;
    width: 4rem;
    height: 4rem;
    background-color: turquoise;
    border: 0.2rem solid #b74b4b;
    font-size: 2rem;
    border-radius: 50%;
    margin: 3rem 1.5rem 3rem;
    transition: 0.3s ease;
    color: white;
}
.social-icon a:hover{
    color: #161616;
    transform: scale(1.3)translate(1.3);
    background-color: #b74b4b;
    box-shadow: 0 0 25px #b74b4b;
}
.btn{
    display: inline-block;
    padding: 1rem 2.8rem;
    background-color: #161616;
    border-radius: 4rem;
    font-size: 1.6rem;
    color:#b74b4b;
    letter-spacing: 0.3rem;
    font-weight: 600;
    border: 2px solid #b74b4b;
    transition: 0.3s ease;
    cursor: pointer;
}
.btn:hover{
    transform: scale3d(1.03);
    background-color: #b74b4b;
    color:#161616;
    box-shadow: 0 0 25px #b74b4b;
}

.typing-taxt{
    font-size: 34px;
    font-weight: 600;
    min-width: 280px;
}

.typing-taxt span{
    position:relative;
}
.typing-taxt span::before{
    content: "software Developer";
    color:#b74b4b;
    animation:words 20s initial;

}

.typing-taxt span::after{
    content: "";
    background-color: #161616;
    position:absolute;
    width: calc(100%+8px);
    height: 100%;
    border-left:3px solid #161616;
    right: -8;
    animation:cursor 0.6s infinite;
}
@keyframes cursor{
    to{
        border-left: 3px solid #b74b4b;
    }
}
@keyframes words{
    0%, 20%{
        content: "Web Developer";
    }
    21%,40%{
        content: "Developer";
    }
    41%,60%{
        content: "Web Desingner";
    }
    61%,80%{
        content: "Youtuber";
    }
    81%,100%{
        content: "Script writer";
    }
}

@media (max-width: 100px) {
    .home{
        gap: 4rem;
    }
    
}
@media(max-width:995px){
    .home{
        flex-direction: column;
        margin: 5rem 4rem;
    }
    .home.home-content h3{
        font-size: 2.5rem;
    }
    .home-content h1{
        font-size: 5rem;
    }
    .home-img img{
        margin: top 4rem;
    }
}
