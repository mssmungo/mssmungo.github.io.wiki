Welcome to the mssmungo.github.io wiki!
free image converter to PDF
image converter to doc
image converter to exel
free PDF image PDF editor
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="description" content="This is my first website. It includes lots of information about my life.">
    <title>My Website - Home</title>
   <style>
body {
backgroud-color: #F5EFD8;
}

   h1 {
            padding: 10px;
            font-size: 1em;
            text-decoration: underline;
            margin-left: 50px;
        }

.header-container {
  display: flex;
  align-items: center;
  width: 350px;
  height: 70px;
  margin-down: 0;
  margin-left: 0;
  background-color:red;
}

header img {
  width: 100px;
  height: auto;
}

header nav {
  margin-left: auto;
}

header nav ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

header nav li {
  display: inline-block;
  margin-right: 20px;
}

footer {
  background-color: #363685; /* Red background color */
  color: white;
  padding: 20px;
  text-align: center;
}
</style>


</head>

<body>
 
  <div class="header-container">
    <img src="logo.png" alt="Website Logo">  <h1>My Website</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </div>
	
  <main>
    <h1 style= color:#80FF00;>This is the home page</h1>
    <p>Content specific to the home page</p>
  </main>
  <p><strong><em>Based on the information provided in the search results, the key differences between a web server and web hosting are:</em></strong></p>
<p>1. Definition:
   - Web Server: A web server is a computer or software that processes incoming network requests over HTTP and stores, processes, and delivers web pages.
   - Web Hosting: Web hosting is the process of using a server to host a website, making it accessible to users via the internet.</p>

<p>2. Purpose:
   - Web Server: The main purpose of a web server is to store, process, and deliver web pages to users.
   - Web Hosting: The main purpose of web hosting is to provide the necessary infrastructure and services to make a website accessible on the internet.</p>

<p>3. Relationship:
   - Web servers are the computers or software that host websites, while web hosting refers to the service of providing the server infrastructure to host those websites.
   - A web host uses web servers to store and deliver the website files to users.</p>

<p>4. Types:
   - Web Servers: Examples include Apache, Nginx, Microsoft IIS, etc.
   - Web Hosting: Examples include shared hosting, VPS hosting, dedicated hosting, cloud hosting, etc.</p>

In summary, the key difference is that a web server is the actual computer or software that hosts and serves web pages, while web hosting is the service that provides the server infrastructure to make websites accessible on the internet. Web hosting utilizes web servers to deliver the website content to users.

<p>Citations:</p>
<p>[1] https://www.geeksforgeeks.org/difference-between-web-server-and-web-host/</p>
<p>[2] https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/Pages_sites_servers_and_search_engines</p>
<p>[3] https://www.twine.net/blog/web-hosting-vs-server/</p>
<p>[4] https://www.redswitches.com/blog/host-vs-server/</p>
</main>

  <div class="footer-container">
    <footer>
  <p>&copy; 2024 My Website</p>
  <ul>
    <li><a href="#">Social Media 1</a></li>
    <li><a href="#">Social Media 2</a></li>
  </ul>
  </div>
  
      <script>
      const headerContainer = document.getElementById('header-container');
const footerContainer = document.getElementById('footer-container');

fetch('header.html')
  .then(response => response.text())
  .then(data => {
    headerContainer.innerHTML = data;
  });

fetch('footer.html')
  .then(response => response.text())
  .then(data => {
    footerContainer.innerHTML = data;
  });
</script>

</body>
</html>