# CLIENT-AND-EDITOR-MAGIC
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Professional Editor Services</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .hero { background: linear-gradient(to right, #6f42c1, #e83e8c); color: white; padding: 4rem 0; text-align: center; }
        .service-card { transition: transform 0.3s; }
        .service-card:hover { transform: scale(1.05); }
        footer { background-color: #343a40; color: white; padding: 1rem 0; text-align: center; }
    </style>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="#">Your Name Editor</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#services">Services</a></li>
                    <li class="nav-item"><a class="nav-link" href="#portfolio">Portfolio</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="container">
            <h1>Welcome to Your Editing Services</h1>
            <p>Professional video, copy, and photo editing. Let's bring your vision to life!</p>
            <a href="#contact" class="btn btn-light btn-lg">Get a Quote</a>
        </div>
    </section>

    <div class="container my-5">
        <section id="services">
            <h2 class="text-center mb-4">My Services</h2>
            <div class="row">
                <div class="col-md-4">
                    <div class="card service-card">
                        <div class="card-body text-center">
                            <h5 class="card-title">Video Editing</h5>
                            <p class="card-text">Cut, color, and polish your videos. Starting at $50/hour.</p>
                            <a href="#contact" class="btn btn-primary">Book Now</a>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card service-card">
                        <div class="card-body text-center">
                            <h5 class="card-title">Copy Editing</h5>
                            <p class="card-text">Proofread and refine your writing. Starting at $30/hour.</p>
                            <a href="#contact" class="btn btn-primary">Book Now</a>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card service-card">
                        <div class="card-body text-center">
                            <h5 class="card-title">Photo Editing</h5>
                            <p class="card-text">Enhance images with Photoshop. Starting at $40/hour.</p>
                            <a href="#contact" class="btn btn-primary">Book Now</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="portfolio" class="mt-5">
            <h2 class="text-center mb-4">Portfolio</h2>
            <div class="row">
                <div class="col-md-4">
                    <img src="https://via.placeholder.com/300x200?text=Video+Edit+Sample" class="img-fluid mb-3" alt="Video Edit">
                    <p>Short film edit for a client.</p>
                </div>
                <div class="col-md-4">
                    <img src="https://via.placeholder.com/300x200?text=Copy+Edit+Sample" class="img-fluid mb-3" alt="Copy Edit">
                    <p>Marketing copy revision.</p>
                </div>
                <div class="col-md-4">
                    <img src="https://via.placeholder.com/300x200?text=Photo+Edit+Sample" class="img-fluid mb-3" alt="Photo Edit">
                    <p>Portrait retouching.</p>
                </div>
            </div>
            <p class="text-center"><a href="#" class="btn btn-secondary">View Full Portfolio</a></p>
        </section>

        <section id="contact" class="mt-5">
            <h2 class="text-center mb-4">Contact Me</h2>
            <form id="contactForm">
                <div class="mb-3">
                    <label for="name" class="form-label">Name</label>
                    <input type="text" class="form-control" id="name" required>
                </div>
                <div class="mb-3">
                    <label for="email" class="form-label">Email</label>
                    <input type="email" class="form-control" id="email" required>
                </div>
                <div class="mb-3">
                    <label for="service" class="form-label">Service Needed</label>
                    <select class="form-control" id="service" required>
                        <option value="">Select...</option>
                        <option value="video">Video Editing</option>
                        <option value="copy">Copy Editing</option>
                        <option value="photo">Photo Editing</option>
                    </select>
                </div>
                <div class="mb-3">
                    <label for="message" class="form-label">Details</label>
                    <textarea class="form-control" id="message" rows="3" required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Inquiry</button>
            </form>
        </section>
    </div>

    <footer>
        <p>&copy; 2023 Your Name. All rights reserved. <a href="#" class="text-light">Privacy Policy</a></p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        // Basic form submission (replace with real backend or service like Formspree)
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you! Your inquiry has been sent. (In a real site, this would email you.)');
            // Integrate with email service here, e.g., fetch('https://formspree.io/your-email', { method: 'POST', body: new FormData(this) });
        });
    </script>
</body>
</html>
