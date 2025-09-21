<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Career Compass - Your Path to Success</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #000000, #1a1a1a);
            color: white;
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(0, 0, 0, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 0;
        }

        .nav-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #007BFF;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #007BFF;
        }

        .auth-btn {
            background: linear-gradient(45deg, #007BFF, #0056b3);
            color: white;
            padding: 8px 20px;
            border: none;
            border-radius: 20px;
            text-decoration: none;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .auth-btn:hover {
            background: linear-gradient(45deg, #0056b3, #004494);
            transform: translateY(-1px);
        }

        .user-menu {
            position: relative;
            display: none;
        }

        .user-menu.active {
            display: block;
        }

        .user-name {
            color: #007BFF;
            margin-right: 1rem;
            font-weight: bold;
        }

        .logout-btn {
            background: transparent;
            color: #ff4757;
            border: 1px solid #ff4757;
            padding: 6px 15px;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: #ff4757;
            color: white;
        }

        /* Pages */
        .page {
            min-height: 100vh;
            padding: 100px 0 50px;
            display: none;
        }

        .page.active {
            display: block;
        }

        /* Welcome Page */
        .welcome-section {
            text-align: center;
            padding: 80px 0;
        }

        .hero-title {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, #007BFF, #0056b3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: 1.2rem;
            margin-bottom: 3rem;
            opacity: 0.9;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin: 4rem 0;
        }

        .feature-card {
            background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
            border: 1px solid #333;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 123, 255, 0.3);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .feature-card h3 {
            color: #007BFF;
            margin-bottom: 1rem;
        }

        .btn {
            display: inline-block;
            background: linear-gradient(45deg, #007BFF, #0056b3);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            text-decoration: none;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 1rem;
        }

        .btn:hover {
            background: linear-gradient(45deg, #0056b3, #004494);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(0, 123, 255, 0.4);
        }

        /* Form Styles */
        .form-container {
            max-width: 800px;
            margin: 0 auto;
            background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid #333;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #007BFF;
            font-weight: bold;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 12px;
            background: #333;
            border: 1px solid #555;
            border-radius: 8px;
            color: white;
            font-size: 1rem;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: #007BFF;
            box-shadow: 0 0 10px rgba(0, 123, 255, 0.3);
        }

        /* Login/Register Page */
        .auth-container {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .auth-box {
            background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
            padding: 3rem 2.5rem;
            border-radius: 20px;
            border: 1px solid #333;
            box-shadow: 0 20px 60px rgba(0, 123, 255, 0.1);
            width: 100%;
            max-width: 450px;
        }

        .auth-header {
            text-align: center;
            margin-bottom: 2rem;
        }

        .auth-header h2 {
            color: #007BFF;
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .auth-header p {
            color: #ccc;
            font-size: 1rem;
        }

        .auth-form .form-group {
            margin-bottom: 1.5rem;
        }

        .auth-form input {
            width: 100%;
            padding: 15px;
            background: #333;
            border: 1px solid #555;
            border-radius: 10px;
            color: white;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .auth-form input:focus {
            outline: none;
            border-color: #007BFF;
            box-shadow: 0 0 15px rgba(0, 123, 255, 0.3);
            transform: translateY(-1px);
        }

        .auth-form input::placeholder {
            color: #888;
        }

        .auth-btn-primary {
            width: 100%;
            background: linear-gradient(45deg, #007BFF, #0056b3);
            color: white;
            padding: 15px;
            border: none;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            margin-bottom: 1rem;
        }

        .auth-btn-primary:hover {
            background: linear-gradient(45deg, #0056b3, #004494);
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(0, 123, 255, 0.4);
        }

        .auth-switch {
            text-align: center;
            margin-top: 1.5rem;
            padding-top: 1.5rem;
            border-top: 1px solid #333;
        }

        .auth-switch a {
            color: #007BFF;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s;
        }

        .auth-switch a:hover {
            color: #0056b3;
        }

        .password-strength {
            margin-top: 0.5rem;
            font-size: 0.8rem;
        }

        .strength-weak { color: #ff4757; }
        .strength-medium { color: #ffa502; }
        .strength-strong { color: #2ed573; }

        .error-message {
            background: rgba(255, 71, 87, 0.1);
            color: #ff4757;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 1rem;
            border-left: 3px solid #ff4757;
        }

        .success-message {
            background: rgba(46, 213, 115, 0.1);
            color: #2ed573;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 1rem;
            border-left: 3px solid #2ed573;
        }
        .results {
            margin-top: 2rem;
            padding: 1.5rem;
            background: linear-gradient(135deg, #2a2a2a, #1a1a1a);
            border-radius: 10px;
            border-left: 4px solid #007BFF;
        }

        /* Articles Section */
        .articles-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .article-card {
            background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
            border-radius: 15px;
            overflow: hidden;
            transition: transform 0.3s;
            border: 1px solid #333;
        }

        .article-card:hover {
            transform: translateY(-5px);
        }

        .article-image {
            width: 100%;
            height: 200px;
            background: linear-gradient(45deg, #007BFF, #0056b3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: white;
        }

        .article-content {
            padding: 1.5rem;
        }

        .article-date {
            color: #007BFF;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .animate-in {
            animation: fadeInUp 0.6s ease-out;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero-title {
                font-size: 2.5rem;
            }
            
            .nav-links {
                display: none;
            }
            
            .auth-buttons {
                display: none !important;
            }
            
            .auth-box {
                margin: 0 10px;
                padding: 2rem 1.5rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="container">
            <div class="nav-content">
                <div class="logo">🧭 Career Compass</div>
                <ul class="nav-links">
                    <li><a href="#" onclick="showPage('welcome')">Home</a></li>
                    <li><a href="#" onclick="showPage('skills')">Skills Analysis</a></li>
                    <li><a href="#" onclick="showPage('interests')">Interest Guide</a></li>
                    <li><a href="#" onclick="showPage('articles')">Tech Trends</a></li>
                </ul>
                <div id="authButtons" class="auth-buttons">
                    <button class="auth-btn" onclick="showPage('login')">Login</button>
                    <button class="auth-btn" onclick="showPage('register')" style="margin-left: 10px;">Register</button>
                </div>
                <div id="userMenu" class="user-menu">
                    <span class="user-name" id="userName"></span>
                    <button class="logout-btn" onclick="logout()">Logout</button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Welcome Page -->
    <div id="welcome" class="page active">
        <div class="container">
            <div class="welcome-section animate-in">
                <h1 class="hero-title">Welcome to Career Compass</h1>
                <p class="hero-subtitle">Navigate your career journey with AI-powered guidance and insights</p>
                
                <div class="features-grid">
                    <div class="feature-card">
                        <div class="feature-icon">🎯</div>
                        <h3>Skills to Career Path</h3>
                        <p>Tell us about your skills and courses, and discover the perfect career opportunities and future learning paths tailored for you.</p>
                        <button class="btn" onclick="showPage('skills')">Analyze My Skills</button>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">💡</div>
                        <h3>Interest to Skills Map</h3>
                        <p>Share your career interests and get a comprehensive roadmap of skills and knowledge you need to achieve your goals.</p>
                        <button class="btn" onclick="showPage('interests')">Explore Interests</button>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">📈</div>
                        <h3>Tech Trends & Future</h3>
                        <p>Stay ahead with the latest technology trends, emerging fields, and future opportunities in the ever-evolving job market.</p>
                        <button class="btn" onclick="showPage('articles')">Read Trends</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Skills Analysis Page -->
    <div id="skills" class="page">
        <div class="container">
            <div class="animate-in">
                <h2 style="text-align: center; margin-bottom: 2rem; color: #007BFF;">Skills to Career Path Analysis</h2>
                
                <div class="form-container">
                    <form id="skillsForm">
                        <div class="form-group">
                            <label for="currentSkills">Current Skills & Technologies</label>
                            <textarea id="currentSkills" rows="4" placeholder="e.g., Python, JavaScript, Data Analysis, Communication, Problem Solving..."></textarea>
                        </div>
                        
                        <div class="form-group">
                            <label for="completedCourses">Completed Courses & Certifications</label>
                            <textarea id="completedCourses" rows="4" placeholder="e.g., Computer Science Degree, AWS Certification, Digital Marketing Course..."></textarea>
                        </div>
                        
                        <div class="form-group">
                            <label for="experience">Experience Level</label>
                            <select id="experience">
                                <option value="beginner">Beginner (0-1 years)</option>
                                <option value="intermediate">Intermediate (1-3 years)</option>
                                <option value="advanced">Advanced (3-5 years)</option>
                                <option value="expert">Expert (5+ years)</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="industry">Preferred Industry (Optional)</label>
                            <select id="industry">
                                <option value="">Any Industry</option>
                                <option value="technology">Technology</option>
                                <option value="finance">Finance</option>
                                <option value="healthcare">Healthcare</option>
                                <option value="education">Education</option>
                                <option value="marketing">Marketing</option>
                                <option value="consulting">Consulting</option>
                            </select>
                        </div>
                        
                        <button type="submit" class="btn">Get Career Recommendations</button>
                    </form>
                    
                    <div id="skillsResults" class="results" style="display: none;">
                        <!-- Results will be populated here -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Interests Page -->
    <div id="interests" class="page">
        <div class="container">
            <div class="animate-in">
                <h2 style="text-align: center; margin-bottom: 2rem; color: #007BFF;">Interest to Skills Roadmap</h2>
                
                <div class="form-container">
                    <form id="interestsForm">
                        <div class="form-group">
                            <label for="careerInterest">Career Interest or Job Role</label>
                            <input type="text" id="careerInterest" placeholder="e.g., Data Scientist, Full Stack Developer, Digital Marketer, UX Designer...">
                        </div>
                        
                        <div class="form-group">
                            <label for="timeFrame">Timeline to Achieve Goal</label>
                            <select id="timeFrame">
                                <option value="3months">3 Months</option>
                                <option value="6months">6 Months</option>
                                <option value="1year">1 Year</option>
                                <option value="2years">2 Years</option>
                                <option value="flexible">Flexible</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="currentLevel">Current Knowledge Level</label>
                            <select id="currentLevel">
                                <option value="complete-beginner">Complete Beginner</option>
                                <option value="some-knowledge">Some Knowledge</option>
                                <option value="intermediate">Intermediate</option>
                                <option value="looking-to-advance">Looking to Advance</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="learningStyle">Preferred Learning Style</label>
                            <select id="learningStyle">
                                <option value="hands-on">Hands-on Projects</option>
                                <option value="structured">Structured Courses</option>
                                <option value="self-paced">Self-paced Learning</option>
                                <option value="mixed">Mixed Approach</option>
                            </select>
                        </div>
                        
                        <button type="submit" class="btn">Get Skills Roadmap</button>
                    </form>
                    
                    <div id="interestsResults" class="results" style="display: none;">
                        <!-- Results will be populated here -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Login Page -->
    <div id="login" class="page">
        <div class="auth-container">
            <div class="auth-box animate-in">
                <div class="auth-header">
                    <h2>Welcome Back</h2>
                    <p>Sign in to continue your career journey</p>
                </div>
                
                <div id="loginError" class="error-message" style="display: none;"></div>
                
                <form id="loginForm" class="auth-form">
                    <div class="form-group">
                        <input type="email" id="loginEmail" placeholder="Email Address" required>
                    </div>
                    
                    <div class="form-group">
                        <input type="password" id="loginPassword" placeholder="Password" required>
                    </div>
                    
                    <button type="submit" class="auth-btn-primary">Sign In</button>
                </form>
                
                <div class="auth-switch">
                    <p>Don't have an account? <a href="#" onclick="showPage('register')">Create one here</a></p>
                </div>
            </div>
        </div>
    </div>

    <!-- Register Page -->
    <div id="register" class="page">
        <div class="auth-container">
            <div class="auth-box animate-in">
                <div class="auth-header">
                    <h2>Create Account</h2>
                    <p>Join Career Compass and start your journey</p>
                </div>
                
                <div id="registerError" class="error-message" style="display: none;"></div>
                <div id="registerSuccess" class="success-message" style="display: none;"></div>
                
                <form id="registerForm" class="auth-form">
                    <div class="form-group">
                        <input type="text" id="registerFullName" placeholder="Full Name" required>
                    </div>
                    
                    <div class="form-group">
                        <input type="email" id="registerEmail" placeholder="Email Address" required>
                    </div>
                    
                    <div class="form-group">
                        <input type="password" id="registerPassword" placeholder="Create Password" required>
                        <div id="passwordStrength" class="password-strength"></div>
                    </div>
                    
                    <div class="form-group">
                        <input type="password" id="confirmPassword" placeholder="Confirm Password" required>
                    </div>
                    
                    <div class="form-group">
                        <select id="userType" required>
                            <option value="">Select User Type</option>
                            <option value="student">Student</option>
                            <option value="graduate">Recent Graduate</option>
                            <option value="professional">Working Professional</option>
                            <option value="career-changer">Career Changer</option>
                        </select>
                    </div>
                    
                    <button type="submit" class="auth-btn-primary">Create Account</button>
                </form>
                
                <div class="auth-switch">
                    <p>Already have an account? <a href="#" onclick="showPage('login')">Sign in here</a></p>
                </div>
            </div>
        </div>
    </div>

    <!-- Articles Page -->
    <div id="articles" class="page">
        <div class="container">
            <div class="animate-in">
                <h2 style="text-align: center; margin-bottom: 2rem; color: #007BFF;">Latest Tech Trends & Future Opportunities</h2>
                
                <div class="articles-grid">
                    <div class="article-card">
                        <div class="article-image">🤖</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Artificial Intelligence & Machine Learning</h3>
                            <p>AI continues to revolutionize industries. From generative AI to autonomous systems, the demand for AI specialists, ML engineers, and AI ethics experts is skyrocketing. Key skills include Python, TensorFlow, PyTorch, and understanding of neural networks.</p>
                        </div>
                    </div>
                    
                    <div class="article-card">
                        <div class="article-image">🔒</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Cybersecurity & Data Privacy</h3>
                            <p>With increasing digital transformation, cybersecurity remains critical. Roles in ethical hacking, security architecture, and privacy compliance are in high demand. Essential skills include network security, cloud security, and privacy regulations knowledge.</p>
                        </div>
                    </div>
                    
                    <div class="article-card">
                        <div class="article-image">☁️</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Cloud Computing & DevOps</h3>
                            <p>Multi-cloud strategies and containerization are becoming standard. Cloud architects, DevOps engineers, and site reliability engineers are highly sought after. Key technologies include Kubernetes, Docker, AWS, Azure, and Infrastructure as Code.</p>
                        </div>
                    </div>
                    
                    <div class="article-card">
                        <div class="article-image">📱</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Extended Reality (XR)</h3>
                            <p>AR, VR, and mixed reality are creating new possibilities in gaming, education, and enterprise. XR developers, 3D artists, and UX designers for immersive experiences are emerging roles with huge potential.</p>
                        </div>
                    </div>
                    
                    <div class="article-card">
                        <div class="article-image">🌱</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Sustainable Technology</h3>
                            <p>Green tech and sustainability are driving innovation. Roles in renewable energy systems, carbon footprint analysis, and sustainable software development are growing. Skills in IoT, data analysis, and environmental science are valuable.</p>
                        </div>
                    </div>
                    
                    <div class="article-card">
                        <div class="article-image">🧬</div>
                        <div class="article-content">
                            <div class="article-date">September 2025</div>
                            <h3>Quantum Computing</h3>
                            <p>As quantum computers become more practical, the need for quantum software developers and researchers is emerging. This field requires strong mathematical foundations, physics knowledge, and specialized programming skills.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // User management
        let currentUser = null;

        // Check if user is logged in on page load
        function checkAuthStatus() {
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                updateUIForLoggedInUser();
            }
        }

        // Update UI for logged in user
        function updateUIForLoggedInUser() {
            document.getElementById('authButtons').style.display = 'none';
            document.getElementById('userMenu').classList.add('active');
            document.getElementById('userName').textContent = currentUser.fullName;
        }

        // Update UI for logged out user
        function updateUIForLoggedOutUser() {
            document.getElementById('authButtons').style.display = 'flex';
            document.getElementById('userMenu').classList.remove('active');
            currentUser = null;
        }

        // Logout function
        function logout() {
            localStorage.removeItem('currentUser');
            updateUIForLoggedOutUser();
            showPage('welcome');
            showMessage('success', 'Successfully logged out!');
        }

        // Show page function
        function showPage(pageId) {
            // Check if user needs to be logged in for certain pages
            if (['skills', 'interests'].includes(pageId) && !currentUser) {
                showPage('login');
                showError('loginError', 'Please login to access this feature.');
                return;
            }

            // Hide all pages
            const pages = document.querySelectorAll('.page');
            pages.forEach(page => page.classList.remove('active'));
            
            // Show selected page
            document.getElementById(pageId).classList.add('active');
            
            // Add animation
            const activePage = document.getElementById(pageId);
            const animateElement = activePage.querySelector('.animate-in');
            if (animateElement) {
                animateElement.style.animation = 'none';
                setTimeout(() => {
                    animateElement.style.animation = 'fadeInUp 0.6s ease-out';
                }, 10);
            }
        }

        // Show error message
        function showError(elementId, message) {
            const errorDiv = document.getElementById(elementId);
            errorDiv.textContent = message;
            errorDiv.style.display = 'block';
            setTimeout(() => {
                errorDiv.style.display = 'none';
            }, 5000);
        }

        // Show success message
        function showSuccess(elementId, message) {
            const successDiv = document.getElementById(elementId);
            successDiv.textContent = message;
            successDiv.style.display = 'block';
            setTimeout(() => {
                successDiv.style.display = 'none';
            }, 5000);
        }

        // Generic message function
        function showMessage(type, message) {
            const messageDiv = document.createElement('div');
            messageDiv.className = type === 'success' ? 'success-message' : 'error-message';
            messageDiv.textContent = message;
            messageDiv.style.position = 'fixed';
            messageDiv.style.top = '100px';
            messageDiv.style.right = '20px';
            messageDiv.style.zIndex = '10000';
            messageDiv.style.minWidth = '300px';
            
            document.body.appendChild(messageDiv);
            
            setTimeout(() => {
                document.body.removeChild(messageDiv);
            }, 5000);
        }

        // Login form handler
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;
            
            // Get users from localStorage (mock database)
            const users = JSON.parse(localStorage.getItem('users') || '[]');
            
            // Find user
            const user = users.find(u => u.email === email && u.password === password);
            
            if (user) {
                currentUser = user;
                localStorage.setItem('currentUser', JSON.stringify(user));
                updateUIForLoggedInUser();
                showPage('welcome');
                showMessage('success', `Welcome back, ${user.fullName}!`);
            } else {
                showError('loginError', 'Invalid email or password. Please try again.');
            }
        });

        // Register form handler
        document.getElementById('registerForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const fullName = document.getElementById('registerFullName').value;
            const email = document.getElementById('registerEmail').value;
            const password = document.getElementById('registerPassword').value;
            const confirmPassword = document.getElementById('confirmPassword').value;
            const userType = document.getElementById('userType').value;
            
            // Validation
            if (password !== confirmPassword) {
                showError('registerError', 'Passwords do not match.');
                return;
            }
            
            if (password.length < 6) {
                showError('registerError', 'Password must be at least 6 characters long.');
                return;
            }
            
            // Get existing users
            const users = JSON.parse(localStorage.getItem('users') || '[]');
            
            // Check if email already exists
            if (users.some(u => u.email === email)) {
                showError('registerError', 'An account with this email already exists.');
                return;
            }
            
            // Create new user
            const newUser = {
                id: Date.now(),
                fullName,
                email,
                password,
                userType,
                registeredAt: new Date().toISOString()
            };
            
            // Save user
            users.push(newUser);
            localStorage.setItem('users', JSON.stringify(users));
            
            showSuccess('registerSuccess', 'Account created successfully! You can now login.');
            
            // Clear form
            document.getElementById('registerForm').reset();
            
            // Redirect to login after 2 seconds
            setTimeout(() => {
                showPage('login');
            }, 2000);
        });

        // Password strength checker
        document.getElementById('registerPassword').addEventListener('input', function(e) {
            const password = e.target.value;
            const strengthDiv = document.getElementById('passwordStrength');
            
            if (password.length === 0) {
                strengthDiv.textContent = '';
                return;
            }
            
            let score = 0;
            if (password.length >= 6) score++;
            if (password.match(/[a-z]/) && password.match(/[A-Z]/)) score++;
            if (password.match(/[0-9]/)) score++;
            if (password.match(/[^a-zA-Z0-9]/)) score++;
            
            if (score < 2) {
                strengthDiv.textContent = 'Weak password';
                strengthDiv.className = 'password-strength strength-weak';
            } else if (score < 3) {
                strengthDiv.textContent = 'Medium strength';
                strengthDiv.className = 'password-strength strength-medium';
            } else {
                strengthDiv.textContent = 'Strong password';
                strengthDiv.className = 'password-strength strength-strong';
            }
        });

        // Skills Form Handler
        document.getElementById('skillsForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const skills = document.getElementById('currentSkills').value;
            const courses = document.getElementById('completedCourses').value;
            const experience = document.getElementById('experience').value;
            const industry = document.getElementById('industry').value;
            
            const resultsDiv = document.getElementById('skillsResults');
            
            // Generate mock recommendations based on input
            let recommendations = generateSkillsRecommendations(skills, courses, experience, industry);
            
            resultsDiv.innerHTML = `
                <h3 style="color: #007BFF; margin-bottom: 1rem;">🎯 Your Career Path Recommendations</h3>
                ${recommendations}
            `;
            
            resultsDiv.style.display = 'block';
            resultsDiv.scrollIntoView({ behavior: 'smooth' });
        });

        // Interests Form Handler
        document.getElementById('interestsForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const interest = document.getElementById('careerInterest').value;
            const timeFrame = document.getElementById('timeFrame').value;
            const level = document.getElementById('currentLevel').value;
            const style = document.getElementById('learningStyle').value;
            
            const resultsDiv = document.getElementById('interestsResults');
            
            let roadmap = generateSkillsRoadmap(interest, timeFrame, level, style);
            
            resultsDiv.innerHTML = `
                <h3 style="color: #007BFF; margin-bottom: 1rem;">🗺️ Your Skills Roadmap for ${interest}</h3>
                ${roadmap}
            `;
            
            resultsDiv.style.display = 'block';
            resultsDiv.scrollIntoView({ behavior: 'smooth' });
        });

        function generateSkillsRecommendations(skills, courses, experience, industry) {
            // Simple AI-like logic to generate recommendations
            const skillsLower = skills.toLowerCase();
            let recommendations = '';
            
            if (skillsLower.includes('python') || skillsLower.includes('data') || skillsLower.includes('machine learning')) {
                recommendations += `
                    <div style="margin-bottom: 1.5rem;">
                        <h4 style="color: #007BFF;">🔬 Data Science & AI Track</h4>
                        <p><strong>Recommended Roles:</strong> Data Scientist, ML Engineer, AI Researcher</p>
                        <p><strong>Next Steps:</strong> Advanced Statistics, Deep Learning, Cloud ML Platforms</p>
                        <p><strong>Salary Range:</strong> $80,000 - $160,000+</p>
                    </div>
                `;
            }
            
            if (skillsLower.includes('javascript') || skillsLower.includes('web') || skillsLower.includes('react')) {
                recommendations += `
                    <div style="margin-bottom: 1.5rem;">
                        <h4 style="color: #007BFF;">💻 Web Development Track</h4>
                        <p><strong>Recommended Roles:</strong> Full Stack Developer, Frontend Specialist, DevOps Engineer</p>
                        <p><strong>Next Steps:</strong> Cloud Services, Microservices, Mobile Development</p>
                        <p><strong>Salary Range:</strong> $70,000 - $140,000+</p>
                    </div>
                `;
            }
            
            if (skillsLower.includes('marketing') || skillsLower.includes('communication') || skillsLower.includes('social')) {
                recommendations += `
                    <div style="margin-bottom: 1.5rem;">
                        <h4 style="color: #007BFF;">📈 Digital Marketing Track</h4>
                        <p><strong>Recommended Roles:</strong> Digital Marketing Manager, Growth Hacker, Content Strategist</p>
                        <p><strong>Next Steps:</strong> Marketing Analytics, SEO/SEM, Marketing Automation</p>
                        <p><strong>Salary Range:</strong> $50,000 - $120,000+</p>
                    </div>
                `;
            }
            
            if (recommendations === '') {
                recommendations = `
                    <div style="margin-bottom: 1.5rem;">
                        <h4 style="color: #007BFF;">🎯 General Career Guidance</h4>
                        <p><strong>Recommended Focus Areas:</strong> Technology, Project Management, Business Analysis</p>
                        <p><strong>Next Steps:</strong> Identify core interests, develop technical skills, gain industry experience</p>
                        <p><strong>Growth Potential:</strong> High demand across multiple industries</p>
                    </div>
                `;
            }
            
            return recommendations + `
                <div style="margin-top: 2rem; padding: 1rem; background: rgba(0, 123, 255, 0.1); border-radius: 8px;">
                    <p><strong>💡 Pro Tip:</strong> Consider combining your existing skills with emerging technologies like AI, blockchain, or cloud computing for maximum market value!</p>
                </div>
            `;
        }

        function generateSkillsRoadmap(interest, timeFrame, level, style) {
            const interestLower = interest.toLowerCase();
            let roadmap = '';
            
            if (interestLower.includes('data scientist') || interestLower.includes('data science')) {
                roadmap = `
                    <div style="margin-bottom: 2rem;">
                        <h4 style="color: #007BFF;">📊 Data Science Learning Path</h4>
                        <div style="margin: 1rem 0;">
                            <strong>Phase 1 (Month 1-2):</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Python Programming Fundamentals</li>
                                <li>Statistics and Probability</li>
                                <li>SQL for Data Analysis</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>Phase 2 (Month 3-4):</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Pandas, NumPy, Matplotlib</li>
                                <li>Data Visualization (Tableau/Power BI)</li>
                                <li>Machine Learning Basics</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>Phase 3 (Month 5-6):</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Advanced ML Algorithms</li>
                                <li>Deep Learning Fundamentals</li>
                                <li>Portfolio Projects</li>
                            </ul>
                        </div>
                    </div>
                `;
            } else if (interestLower.includes('web developer') || interestLower.includes('full stack')) {
                roadmap = `
                    <div style="margin-bottom: 2rem;">
                        <h4 style="color: #007BFF;">🌐 Full Stack Development Path</h4>
                        <div style="margin: 1rem 0;">
                            <strong>Frontend Skills:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>HTML5, CSS3, JavaScript ES6+</li>
                                <li>React.js or Vue.js</li>
                                <li>Responsive Design & CSS Frameworks</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>Backend Skills:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Node.js or Python (Django/Flask)</li>
                                <li>Database Design (SQL & NoSQL)</li>
                                <li>RESTful APIs & GraphQL</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>DevOps & Deployment:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Git Version Control</li>
                                <li>Cloud Platforms (AWS/Azure)</li>
                                <li>CI/CD Pipelines</li>
                            </ul>
                        </div>
                    </div>
                `;
            } else {
                roadmap = `
                    <div style="margin-bottom: 2rem;">
                        <h4 style="color: #007BFF;">🎯 Custom Learning Path for ${interest}</h4>
                        <div style="margin: 1rem 0;">
                            <strong>Foundation Skills:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Industry-specific technical skills</li>
                                <li>Communication and presentation</li>
                                <li>Project management basics</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>Advanced Skills:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Leadership and team management</li>
                                <li>Strategic thinking</li>
                                <li>Cross-functional collaboration</li>
                            </ul>
                        </div>
                        <div style="margin: 1rem 0;">
                            <strong>Specialized Knowledge:</strong>
                            <ul style="margin-left: 1.5rem; margin-top: 0.5rem;">
                                <li>Industry trends and innovations</li>
                                <li>Regulatory and compliance knowledge</li>
                                <li>Emerging technologies in your field</li>
                            </ul>
                        </div>
                    </div>
                `;
            }
            
            return roadmap + `
                <div style="margin-top: 2rem; padding: 1rem; background: rgba(0, 123, 255, 0.1); border-radius: 8px;">
                    <p><strong>📚 Recommended Resources:</strong> Coursera, edX, Udemy for structured learning | GitHub for project showcase | LinkedIn Learning for professional skills | Stack Overflow and dev communities for support</p>
                </div>
            `;
        }

        // Initialize with welcome page and check auth status
        checkAuthStatus();
        showPage('welcome');
    </script>
</body>
</html>
