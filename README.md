# Scoopreme_Part3
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/Style.css" />
 
  
</head>
 <script src="JS/datetime.js"></script>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<div class="image-background">
  <img src="images/Ice cream11.jpeg" alt="Ice Cream"/>
  <div class="overlay">
    <h1>Where Every Scoop Reigns Supreme</h1>
    
  </div>
</div>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>About Us - Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/About.css" />
  <script src="JS/Java2.js"></script>
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html" class="active">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main class="about-container">
  <section class="intro">
    <h1>ORDER YOUR SCOOP TODAY!!!</h1>
   
  </section>

  <section class="about-text">
    <h2>About Us</h2>
    <p>
      Scoopreme Ice Cream Shop was founded by Vincent McPhee and Poppy Walker as a small ice cream shop. 
      Our goal is to create joy through handcrafted frozen treats. What began as a small partnership-run parlor has grown into a beloved community favorite, known for bold flavors, creamy textures, and desserts that spark smiles.
    </p>
  </section>

  <section class="image-block">
    <img src="images/Ice cream18.jpeg" alt="Scoopreme customers eating ice cream" />
  </section>

  <section class="mission-text">
    <h3>Our Mission</h3>
    <p>
      To spread happiness one scoop at a time with premium-quality ice cream made with love and creativity.
    </p>
    <p><i>WHERE EVERY SCOOP REIGNS SUPREME</i></p>
  </section>

  <section class="image-block">
    <img src="images/Ice cream23.jpeg" alt="Scoopreme Ice cream shop" />
  </section>

  <section class="vision-text">
    <h3>Our Vision</h3>
    <p>
      To establish Scoopreme as a leading ice cream brand that connects people and brightens communities, offering unforgettable flavors and joyful experiences.
    </p>
  </section>

  <section class="image-block">
    <img src="images/Ice cream38.jpeg" alt="Scoopreme staff serving ice cream" />
  </section>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Blog - Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/Blog.css" />
  <script src="JS/datetime.js"></script>
  
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html" class="active">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main class="blog-container">
  <article class="blog-post">
    <img src="images/Ice cream70.jpg" alt="Ice cream launch" />
    <h2>New Seasonal Flavors!</h2>
    <p>We’re excited to announce our new seasonal flavors this summer: Chai Latte Swirl, Rhubarb Crumble, and Coconut Dream! Each scoop is crafted with fresh ingredients to keep you cool all season long.</p>
  </article>

  <article class="blog-post">
    <img src="images/Ice cream71.jpeg" alt="Ice cream and family" />
    <h2>5 Fun Ice Cream Facts</h2>
    <p>Did you know ice cream cones were invented at the 1904 World’s Fair? Discover more fun ice cream facts to share while enjoying your next Scoopreme treat!</p>
  </article>

  <article class="blog-post">
    <img src="images/Ice cream72.png" alt="Behind the scenes" />
    <h2>Behind the Scenes at Scoopreme</h2>
    <p>Take a peek into our kitchen! From mixing the freshest ingredients to hand-scooping your favorite flavors, here’s how the magic happens at Scoopreme.</p>
  </article>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

<script>
document.addEventListener("DOMContentLoaded", () => {
  const posts = document.querySelectorAll(".blog-post");

  // Fade in animation on load
  posts.forEach((post, i) => {
    post.style.opacity = "0";
    post.style.transform = "translateY(40px)";
    post.style.transition = "0.7s ease";

    setTimeout(() => {
      post.style.opacity = "1";
      post.style.transform = "translateY(0)";
    }, 200 * i);
  });
});

// Scroll reveal effect
window.addEventListener("scroll", () => {
  const posts = document.querySelectorAll(".blog-post");

  posts.forEach(post => {
    const rect = post.getBoundingClientRect();
    if (rect.top < window.innerHeight - 50) {
      post.style.opacity = "1";
      post.style.transform = "translateY(0)";
    }
  });
});

// Interactive card hover + click highlight
document.querySelectorAll(".blog-post").forEach(post => {
  // Hover scale
  post.addEventListener("mouseenter", () => {
    post.style.transform = "scale(1.02)";
    post.style.transition = "0.3s";
  });

  post.addEventListener("mouseleave", () => {
    post.style.transform = "scale(1)";
  });

  // Click glow effect
  post.addEventListener("click", () => {
    post.style.boxShadow = "0 0 18px rgba(255, 153, 0, 0.8)";
    setTimeout(() => {
      post.style.boxShadow = "";
    }, 800);
  });
});
</script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Contact Us - Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/Contact us.css" />
  <script src="JS/datetime.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/emailjs-com@2/dist/email.min.js"></script>
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html" class="active">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main class="contact-container">
  <section class="contact-info">
    <h2>Get in Touch</h2>

    <!-- Existing Contact Info -->
    <p><strong>Address:</strong> 209 Smit Street, Johannesburg, South Africa</p>
    <p><strong>Phone:</strong> +27 12 345 6789</p>
    <p><strong>Email:</strong> <a href="mailto:shatadimafane@gmail.com">shatadimafane@gmail.com</a></p>
    <p><strong>Opening Hours:</strong><br>
      Mon – Fri: 9am – 6pm<br>
      Sat – Sun: 10am – 3pm</p>
  </section>
  
      <!-- Contact Form -->
    <form id="contactForm">
      <div class="field">
        <label for="name">Full Name</label>
        <input type="text" id="name" name="name" required minlength="2">
        <div class="error" id="nameError"></div>
      </div>
      <div class="field">
        <label for="email">Email Address</label>
        <input type="email" id="email" name="email" required>
        <div class="error" id="emailError"></div>
      </div>
      <div class="field">
        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>
        <div class="error" id="messageError"></div>
      </div>
      <button type="submit">Submit</button>
      <button type="reset">Clear</button>
      <div id="formSuccess" class="success"></div>
    </form>

  <section class="map-container">
    <h2>See Our Location</h2>
    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3580.068454069007!2d28.03729047486046!3d-26.194451377082558!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x1e950c1f2fd4755b%3A0x9684893c8f913cec!2sBraamfontein%20Gate!5e0!3m2!1sen!2sza!4v1758905503209!5m2!1sen!2sza" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
  </section>

  <section class="map-container">
    <h2>Our Other Branch</h2>
    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3563.961203613835!2d27.101803774880615!3d-26.713686376766343!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x1e96813b8a9c3281%3A0x6e180475eb59cca1!2sMooiRivier%20Mall!5e0!3m2!1sen!2sza!4v1758905550216!5m2!1sen!2sza" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
  </section>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

<!-- External JS for Form Validation -->
<script src="Javascript.js"></script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Gallery - Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/gallery.css" />
  <script src="JS/datetime.js"></script>
  <style>
  .gallery img {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .gallery img:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px rgba(255, 105, 180, 0.7);
  }
</style>

  <script>
    // Lightbox functionality
    let currentImageIndex = 0;
    const images = [
      { src: 'images/Ice cream20.jpeg', caption: 'Siblings eating ice cream Image 1' },
      { src: 'images/Ice cream36.jpeg', caption: 'Happy Scoopreme employer Image 2' },
      { src: 'images/Ice cream68.jpeg', caption: 'Adam Sandler eating ice cream Image 3' },
      { src: 'images/Ice cream25.jpeg', caption: 'A selection of ice cream flavours Image 4' },
      { src: 'images/Ice cream31.jpeg', caption: 'Special dessert at Scoopreme Image 5' },
      { src: 'images/Ice cream24.jpeg', caption: 'Delicious waffle ice cream Image 6' },
      { src: 'images/Ice cream10.jpeg', caption: 'Our famous limited ice cream cone Image 7' },
      { src: 'images/Ice cream27.jpeg', caption: 'Our selection of ice cream scoops Image 8' },
      { src: 'images/Ice cream48.jpeg', caption: 'Our famous strawberry ice cream cone Image 9' },
      { src: 'images/Ice cream63.jpeg', caption: 'Our chocolate brownie served with a scoop of ice cream Image 10' },
      { src: 'images/Ice cream65.jpeg', caption: 'Waffles served with a scoop of ice cream Image 11' },
      { src: 'images/Ice cream56.jpeg', caption: 'Two dessert cups served with ice cream Image 12' },
      { src: 'images/Ice cream26.jpeg', caption: 'Content creator taking pictures of Scoopreme ice cream Image 13' },
      { src: 'images/Ice cream69.jpeg', caption: 'Friends enjoying ice cream together Images 14' },
      { src: 'images/Ice cream55.jpeg', caption: 'Our delicious blueberry ice cream Images 15' }
    ];

    function openLightbox(src, caption) {
      const lightbox = document.getElementById('lightbox');
      const lightboxImg = document.getElementById('lightbox-img');
      const lightboxCaption = document.getElementById('lightbox-caption');
      currentImageIndex = images.findIndex(img => img.src === src);
      lightboxImg.src = src;
      lightboxCaption.textContent = caption;
      lightbox.style.display = 'flex';
      document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
      const lightbox = document.getElementById('lightbox');
      lightbox.style.display = 'none';
      document.body.style.overflow = 'auto';
    }

    function changeImage(direction) {
      currentImageIndex += direction;
      if (currentImageIndex < 0) currentImageIndex = images.length - 1;
      if (currentImageIndex >= images.length) currentImageIndex = 0;
      const lightboxImg = document.getElementById('lightbox-img');
      const lightboxCaption = document.getElementById('lightbox-caption');
      lightboxImg.src = images[currentImageIndex].src;
      lightboxCaption.textContent = images[currentImageIndex].caption;
    }

    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('lightbox').addEventListener('click', (e) => {
        if (e.target === document.getElementById('lightbox')) closeLightbox();
      });
    });
  </script>
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html" class="active">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main>
  <h1>Scoopreme Gallery</h1>
  <p class="subtitle">Sweet moments captured at Scoopreme</p>
  <section class="gallery">
    <img src="images/Ice cream20.jpeg" alt="Siblings enjoying Scoopreme Ice cream" onclick="openLightbox(this.src, 'Siblings eating ice cream Image 1')" />
    <img src="images/Ice cream36.jpeg" alt="Happy Scoopreme employer serving ice cream" onclick="openLightbox(this.src, 'Happy Scoopreme employer Image 2')" />
    <img src="images/Ice cream68.jpeg" alt="Adam Sandler eating ice cream at Scoopreme" onclick="openLightbox(this.src, 'Adam Sandler eating ice cream Image 3')" />
    <img src="images/Ice cream25.jpeg" alt="A selection of different ice cream flavours" onclick="openLightbox(this.src, 'A selection of ice cream flavours Image 4')" />
    <img src="images/Ice cream31.jpeg" alt="Special dessert at Scoopreme" onclick="openLightbox(this.src, 'Special dessert at Scoopreme Image 5')" />
    <img src="images/Ice cream24.jpeg" alt="Delicious waffle cone ice cream" onclick="openLightbox(this.src, 'Delicious waffle ice cream Image 6')" />
    <img src="images/Ice cream10.jpeg" alt="Our famous limited ice cream" onclick="openLightbox(this.src, 'Our famous limited ice cream cone Image 7')" />
    <img src="images/Ice cream27.jpeg" alt="Our selection of our delicious ice cream" onclick="openLightbox(this.src, 'Our selection of ice cream scoops Image 8')" />
    <img src="images/Ice cream48.jpeg" alt="Our famous strawberry ice cream cone" onclick="openLightbox(this.src, 'Our famous strawberry ice cream cone Image 9')" />
    <img src="images/Ice cream63.jpeg" alt="Our chocolate brownie dessert served with a scoop of ice cream" onclick="openLightbox(this.src, 'Our chocolate brownie served with a scoop of ice cream Image 10')" />
    <img src="images/Ice cream65.jpeg" alt="Waffles served with a scoop of ice cream" onclick="openLightbox(this.src, 'Waffles served with a scoop of ice cream Image 11')" />
    <img src="images/Ice cream56.jpeg" alt="Two dessert cups served with ice cream" onclick="openLightbox(this.src, 'Two dessert cups served with ice cream Image 12')" />
    <img src="images/Ice cream26.jpeg" alt="Content creator taking a picture of Scoopreme Ice cream" onclick="openLightbox(this.src, 'Content creator taking pictures of Scoopreme ice cream Image 13')" />
    <img src="images/Ice cream69.jpeg" alt="Friends enjoying Scoopreme ice cream together" onclick="openLightbox(this.src, 'Friends enjoying ice cream together Images 14')" />
    <img src="images/Ice cream55.jpeg" alt="Our delicious blueberry ice cream" onclick="openLightbox(this.src, 'Our delicious blueberry ice cream Images 15')" />
  </section>
</main>

<!-- Lightbox container -->
<div id="lightbox">
  <div class="lightbox-controls">
    <button onclick="changeImage(-1)">&#10094;</button>
    <button onclick="changeImage(1)">&#10095;</button>
  </div>
  <img id="lightbox-img" src="" alt="Lightbox Image" />
  <div id="lightbox-caption"></div>
</div>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Menu - Scoopreme Ice Cream Shop</title>
  <meta name="description" content="Explore Scoopreme Ice Cream Shop's delicious menu: classic, vegan, seasonal flavors and desserts with irresistible prices.">
  <meta name="keywords" content="Ice Cream, Vegan Ice Cream, Seasonal Ice Cream, Desserts, Scoopreme">
  <meta name="author" content="Scoopreme Ice Cream Shop">
  <link rel="stylesheet" href="CSS/menu.css" />
  <script src="JS/datetime.js"></script>

  <script>
    document.addEventListener('DOMContentLoaded', () => {
      // Hover effect to highlight menu items
      const items = document.querySelectorAll('.menu-item');
      items.forEach(item => {
        item.addEventListener('mouseenter', () => {
          item.style.transform = "scale(1.05)";
          item.style.transition = "0.3s";
        });
        item.addEventListener('mouseleave', () => {
          item.style.transform = "scale(1)";
        });
      });

      const menuSections = document.querySelectorAll('.menu-section h2');
      menuSections.forEach(section => {
        section.style.cursor = 'pointer';
        section.addEventListener('click', () => {
          const menuGrid = section.nextElementSibling;
          menuGrid.style.display = menuGrid.style.display === 'none' ? 'grid' : 'grid';
        });
      });

      // Search/filter functionality
      const searchInput = document.getElementById('menu-search');
      searchInput.addEventListener('keyup', () => {
        const query = searchInput.value.toLowerCase();
        items.forEach(item => {
          const text = item.querySelector('p').textContent.toLowerCase();
          item.style.display = text.includes(query) ? 'block' : 'none';
        });
      });
    });
  </script>
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html" class="active">Menu</a></li>
      <li><a href="Order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main>
  <!-- Search Bar -->
  <div class="menu-search-container">
    <input type="text" id="menu-search" placeholder="Search for flavors or desserts..." 
           style="width: 100%; max-width: 600px; font-size: 1.2rem; padding: 12px;">
  </div>

  <section class="menu-section">
    <h2>Classic Flavors</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <img src="Images/Ice cream39.jpeg" alt="Vanilla Classic">
        <p>Vanilla Classic - R25</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream35.jpeg" alt="Chocolate Supreme">
        <p>Chocolate Supreme - R30</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream52.jpeg" alt="Strawberry Swirl">
        <p>Strawberry Swirl - R28</p>
      </div>
    </div>
  </section>

  <section class="menu-section vegan">
    <h2>Vegan Flavors</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <img src="Images/Ice cream46.jpeg" alt="Mango Sorbet">
        <p>Mango Sorbet - R27</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream49.jpeg" alt="Raspberry Sorbet">
        <p>Raspberry Sorbet - R27</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream44.jpeg" alt="Coconut Milk">
        <p>Coconut Milk - R29</p>
      </div>
    </div>
  </section>

  <section class="menu-section seasonal">
    <h2>Seasonal Flavors</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <img src="Images/Ice cream50.jpeg" alt="Pumpkin Spice">
        <p>Pumpkin Spice - R32</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream42.jpeg" alt="Peppermint Swirl">
        <p>Peppermint Swirl - R32</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream54.jpeg" alt="Blueberry Lemon">
        <p>Blueberry Lemon - R30</p>
      </div>
    </div>
  </section>

  <section class="menu-section desserts">
    <h2>Desserts Menu</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <img src="Images/Ice cream57.jpeg" alt="Salted Caramel Delight">
        <p>Salted Caramel Delight - R35</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream21.jpeg" alt="Oreo Dessert">
        <p>Oreo Dessert - R33</p>
      </div>
      <div class="menu-item">
        <img src="Images/Ice cream62.jpeg" alt="Chocolate Brownie">
        <p>Chocolate Brownie - R36</p>
      </div>
    </div>
  </section>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>News - Scoopreme Ice Cream Shop</title>
  <link rel="stylesheet" href="CSS/News.css" />
  <script src="JS/datetime.js"></script>
</head>
<body>

<header>
  <div class="logo">
    <img src="images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="order now.html">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html" class="active">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main class="news-container">
  <article class="news-article">
    <img src="images/Ice cream73.png" alt="Grand Opening" />
    <h2>Grand Opening of Our New Branch</h2>
    <p class="date">October 08, 2025</p>
    <p>We are thrilled to announce the opening of Scoopreme’s brand-new branch in Potchefstroom! Join us for free tastings, live music, and exclusive offers throughout the week.</p>
  </article>

  <article class="news-article">
    <img src="images/Ice cream74.png" alt="Promo" />
    <h2>Buy One Get One Free Fridays</h2>
    <p class="date">September 01, 2025</p>
    <p>Every Friday this month, enjoy a special promotion: buy one scoop and get the second one absolutely free! Bring a friend and double the fun.</p>
  </article>

  <article class="news-article">
    <img src="images/Ice cream75.png" alt="Event" />
    <h2>Scoopreme Ice Cream Festival</h2>
    <p class="date">October 18, 2025</p>
    <p>Our annual Ice Cream Festival is back! Experience live demonstrations, ice cream eating contests, and the unveiling of our newest seasonal flavors.</p>
  </article>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

<script>
// Fade-in animation for articles on scroll
const articles = document.querySelectorAll('.news-article');

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.style.opacity = "1";
      entry.target.style.transform = "translateY(0)";
    }
  });
}, { threshold: 0.2 });

articles.forEach(article => {
  article.style.opacity = "0";
  article.style.transform = "translateY(40px)";
  article.style.transition = "all 0.8s ease";
  observer.observe(article);
});


// Add "Read More" expandable effect
articles.forEach(article => {
  const paragraph = article.querySelector('p:last-of-type');
  const fullText = paragraph.textContent;

  if (fullText.length > 120) {
    const shortText = fullText.substring(0, 120) + "...";

    paragraph.textContent = shortText;

    const btn = document.createElement("button");
    btn.textContent = "Read More";
    btn.style.marginTop = "10px";
    btn.style.background = "#e68450";
    btn.style.color = "white";
    btn.style.border = "none";
    btn.style.padding = "6px 12px";
    btn.style.cursor = "pointer";
    btn.style.borderRadius = "5px";

    let expanded = false;

    btn.addEventListener('click', () => {
      if (!expanded) {
        paragraph.textContent = fullText;
        btn.textContent = "Show Less";
        expanded = true;
      } else {
        paragraph.textContent = shortText;
        btn.textContent = "Read More";
        expanded = false;
      }
    });

    article.appendChild(btn);
  }
});


// Back to top button
const backToTop = document.createElement("button");
backToTop.textContent = "↑ Top";
backToTop.style.position = "fixed";
backToTop.style.bottom = "25px";
backToTop.style.right = "25px";
backToTop.style.padding = "10px 15px";
backToTop.style.border = "none";
backToTop.style.background = "#f7a072";
backToTop.style.color = "white";
backToTop.style.fontSize = "16px";
backToTop.style.borderRadius = "8px";
backToTop.style.cursor = "pointer";
backToTop.style.display = "none";
document.body.appendChild(backToTop);

window.addEventListener("scroll", () => {
  backToTop.style.display = window.scrollY > 400 ? "block" : "none";
});

backToTop.addEventListener("click", () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});
</script>

</body>
</html>


</head>
<body>
<script src="JS/datetime.js"></script>

<header>
  <div class="logo">
    <img src="Images/Scoopreme.png" alt="Scoopreme Logo"/>
  </div>
  <nav>
    <ul class="nav-links">
      <li><a href="about.html">About Us</a></li>
      <li><a href="gallery.html">Gallery</a></li>
      <li><a href="menu.html">Menu</a></li>
      <li><a href="Order now.html" class="active">Order Now</a></li>
      <li><a href="blog.html">Blog</a></li>
      <li><a href="news.html">News</a></li>
      <li><a href="contact.html">Contact Us</a></li>
    </ul>
  </nav>
</header>

<main class="order-container">
  <h2>Fill in Your Order</h2>
  <form action="submit_order.php" method="post">
    <div class="form-group">
      <label for="name">Full Name</label>
      <input type="text" id="name" name="name" required />
    </div>

    <div class="form-group">
      <label for="phone">Phone Number</label>
      <input type="tel" id="phone" name="phone" required />
    </div>

    <div class="form-group">
      <label for="email">Email Address</label>
      <input type="email" id="email" name="email" />
    </div>

    <div class="form-group">
      <label for="address">Delivery Address</label>
      <textarea id="address" name="address" rows="3" required></textarea>
    </div>

    <div class="form-group">
      <label for="flavour">Choose Your Flavour</label>
      <select id="flavour" name="flavour" required>
        <option value="">-- Select Flavour --</option>
        <option>Vanilla Classic</option>
        <option>Chocolate Supreme</option>
        <option>Strawberry Swirl</option>
        <option>Crispy Mint</option>
        <option>Almond Chocolate</option>
        <option>Mango Sorbet (Vegan)</option>
        <option>Raspberry Sorbet</option>
        <option>Coconut Milk</option>
        <option>Pumpkin Spice</option>
        <option>Peppermint Swirl</option>
        <option>Blueberry Lemon</option>
        <option>Salted Caramel Delight</option>
      </select>
    </div>

    <div class="form-group">
      <label>Choose Toppings</label>
      <div class="checkbox-group">
        <label><input type="checkbox" name="toppings[]" value="Sprinkles" /> Sprinkles</label>
        <label><input type="checkbox" name="toppings[]" value="Chocolate Chips" /> Chocolate Chips</label>
        <label><input type="checkbox" name="toppings[]" value="Caramel Drizzle" /> Caramel Drizzle</label>
        <label><input type="checkbox" name="toppings[]" value="Oreo Crumbs" /> Oreo Crumbs</label>
        <label><input type="checkbox" name="toppings[]" value="Cherries" /> Cherries</label>
      </div>
    </div>

    <div class="form-group">
      <label for="size">Select Size</label>
      <select id="size" name="size" required>
        <option value="">-- Choose Size --</option>
        <option>Small Cup</option>
        <option>Medium Cup</option>
        <option>Large Cup</option>
        <option>Waffle Cone</option>
        <option>Family Tub (2L)</option>
      </select>
    </div>

    <div class="form-group">
      <label for="quantity">Quantity</label>
      <input type="number" id="quantity" name="quantity" min="1" value="1" required />
    </div>

    <div class="form-group">
      <label for="notes">Special Instructions</label>
      <textarea id="notes" name="notes" rows="3" placeholder="Any allergies, extra sauce, etc."></textarea>
    </div>

    <button type="submit">Place Order</button>
  </form>
</main>

<footer>
  <p>&copy; ST10487270 2025 Scoopreme Ice Cream Shop. All rights reserved.</p>
</footer>

</body>
</html>




</body>
</html>
