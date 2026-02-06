# SCT_WD_1
Responsive Landing Page

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Interactive Fixed Navigation Menu</title>

  <style>
    /* Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    /* Navbar */
    #navbar {
      position: fixed;
      top: 0;
      width: 100%;
      background-color: transparent;
      padding: 15px 0;
      transition: background-color 0.3s ease, box-shadow 0.3s ease;
      z-index: 1000;
    }

    /* Navbar when scrolled */
    #navbar.scrolled {
      background-color: #1e1e1e;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
    }

    /* Menu */
    .nav-menu {
      display: flex;
      justify-content: center;
      list-style: none;
    }

    /* Menu links */
    .nav-menu li a {
      color: white;
      text-decoration: none;
      padding: 10px 20px;
      font-size: 18px;
      transition: background-color 0.3s, color 0.3s;
    }

    /* Hover effect */
    .nav-menu li a:hover {
      background-color: #00adb5;
      color: black;
      border-radius: 5px;
    }

    /* Page content */
    .content {
      height: 2000px;
      padding-top: 120px;
      text-align: center;
      background: linear-gradient(#393e46, #eeeeee);
      color: white;
    }
  </style>
</head>

<body>

  <!-- Navigation Bar -->
  <nav id="navbar">
    <ul class="nav-menu">
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Services</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>

  <!-- Page Content -->
  <div class="content">
    <h1>Interactive Navigation Menu</h1>
    <p>Scroll down to see the navbar change color.</p>
  </div>

  <!-- JavaScript -->
  <script>
    window.addEventListener("scroll", function () {
      const navbar = document.getElementById("navbar");

      if (window.scrollY > 50) {
        navbar.classList.add("scrolled");
      } else {
        navbar.classList.remove("scrolled");
      }
    });
  </script>

</body>
</html>
