vapehub/
[index.html](https://github.com/user-attachments/files/22490780/index.html)
static/
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vape Hub Kenya</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://unpkg.com/aos@2.3.1/dist/aos.css" />
</head>
<body class="bg-gray-50 font-sans leading-normal tracking-normal">
  <!-- Header -->
  <header class="bg-gradient-to-r from-purple-600 to-pink-500 p-6 text-white shadow-lg">
    <div class="container mx-auto flex justify-between items-center">
      <h1 class="text-3xl font-bold">Vape Hub Kenya</h1>
      <nav>
        <ul class="flex space-x-6">
          <li><a href="#products" class="hover:text-yellow-300">Products</a></li>
          <li><a href="#about" class="hover:text-yellow-300">About</a></li>
          <li><a href="#contact" class="hover:text-yellow-300">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative bg-cover bg-center h-screen flex items-center justify-center" style="background-image: url('static/images/hero.jpg');">
    <div class="bg-black bg-opacity-50 p-10 rounded-xl text-center text-white">
      <h2 class="text-5xl font-extrabold mb-4" data-aos="fade-up">Premium Vapes, Unique Flavors</h2>
      <p class="text-lg mb-6" data-aos="fade-up" data-aos-delay="200">Affordable and exclusive vape products across Kenya</p>
      <a href="#products" class="bg-yellow-400 text-black font-bold px-6 py-3 rounded-lg hover:bg-yellow-300 transition" data-aos="fade-up" data-aos-delay="400">Shop Now</a>
    </div>
  </section>

  <!-- Products Section -->
  <section id="products" class="py-20 bg-gray-100">
    <div class="container mx-auto text-center mb-12">
      <h3 class="text-4xl font-bold text-gray-800 mb-4" data-aos="fade-down">Our Products</h3>
      <p class="text-gray-600">Explore our wide range of vapes and flavors</p>
    </div>
    <div class="container mx-auto grid md:grid-cols-3 gap-8">
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden" data-aos="fade-up">
        <img src="static/images/cappuccino.jpg" alt="Cappuccino Flavor" class="w-full h-48 object-cover">
        <div class="p-6">
          <h4 class="text-2xl font-semibold mb-2">Cappuccino</h4>
          <p class="text-gray-600 mb-4">Rich coffee-inspired flavor to keep you energized.</p>
          <button class="bg-purple-600 text-white px-4 py-2 rounded-lg hover:bg-purple-500">Buy Now</button>
        </div>
      </div>
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden" data-aos="fade-up" data-aos-delay="200">
        <img src="static/images/strawberry.jpg" alt="Strawberry Flavor" class="w-full h-48 object-cover">
        <div class="p-6">
          <h4 class="text-2xl font-semibold mb-2">Strawberry</h4>
          <p class="text-gray-600 mb-4">Sweet and refreshing fruity vape flavor.</p>
          <button class="bg-purple-600 text-white px-4 py-2 rounded-lg hover:bg-purple-500">Buy Now</button>
        </div>
      </div>
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden" data-aos="fade-up" data-aos-delay="400">
        <img src="static/images/mint.jpg" alt="Mint Flavor" class="w-full h-48 object-cover">
        <div class="p-6">
          <h4 class="text-2xl font-semibold mb-2">Mint</h4>
          <p class="text-gray-600 mb-4">Cool, crisp, and refreshing experience.</p>
          <button class="bg-purple-600 text-white px-4 py-2 rounded-lg hover:bg-purple-500">Buy Now</button>
        </div>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="py-20">
    <div class="container mx-auto text-center max-w-3xl" data-aos="fade-up">
      <h3 class="text-4xl font-bold mb-4 text-gray-800">About Us</h3>
      <p class="text-gray-600">At Vape Hub Kenya, we are committed to bringing affordable, high-quality vapes with unique flavors to the Kenyan market. Our mission is to redefine vaping experiences with creativity and affordability.</p>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="py-20 bg-gray-100">
    <div class="container mx-auto text-center max-w-3xl" data-aos="fade-up">
      <h3 class="text-4xl font-bold mb-4 text-gray-800">Contact Us</h3>
      <p class="text-gray-600 mb-6">Have questions or want to order? Get in touch with us today!</p>
      <a href="mailto:info@vapehubkenya.com" class="bg-purple-600 text-white px-6 py-3 rounded-lg hover:bg-purple-500">Email Us</a>
    </div>
  </section>

  
  
