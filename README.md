
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Jarquell Wilson | Data Analytics Portfolio</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Great Vibes, cursive;
            background: #f5f7fb;
            color: #263449;
            font-size: 3rem;
            line-height: 1.7;
        }

        header {
            background: #14263f;
            color: white;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        header h2 {
            font-size: 21px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            font-size: 14px;
        }

        nav a:hover {
            color: #8cc8e8;
        }

        .hero {
            background: #e7eef7;
            padding: 85px 8%;
            text-align: center;
        }

        .hero h1 {
            font-size: 40px;
            color: #14263f;
            margin-bottom: 12px;
        }

        .hero p {
            max-width: 700px;
            margin: auto;
            font-size: 18px;
        }

        .button {
            display: inline-block;
            margin-top: 25px;
            padding: 12px 23px;
            background: #205b85;
            color: white;
            border-radius: 6px;
            text-decoration: none;
        }

        section {
            padding: 55px 9%;
        }

        section h2 {
            color: #14263f;
            margin-bottom: 20px;
            font-size: 27px;
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .skill {
            background: #dce9f4;
            color: #173c5c;
            padding: 9px 16px;
            border-radius: 20px;
            font-size: 14px;
        }

        .project {
            background: white;
            padding: 25px;
            border-radius: 9px;
            margin-bottom: 20px;
            box-shadow: 0 3px 12px rgba(0,0,0,.05);
        }

        .project h3 {
            color: #205b85;
            margin-bottom: 10px;
        }

        .project a {
            color: #205b85;
            font-weight: bold;
        }

        footer {
            background: #14263f;
            color: white;
            text-align: center;
            padding: 25px;
        }

        @media (max-width: 600px) {
            header {
                gap: 12px;
            }

            nav a {
                margin-left: 0;
                margin-right: 12px;
            }

            .hero h1 {
                font-size: 30px;
            }

            section {
                padding: 40px 6%;
            }
        }
    </style>
</head>

<body>

<header>
    <h2>Jarquell Wilson</h2>

    <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<div class="hero">
    <h1> Data Analyst</h1>

    <p>
        Transforming data into meaningful insights
        through Python, SQL, statistical analysis,
        and data visualization.
    </p>

    <a href="#projects" class="button">
        Explore My Projects
    </a>
</div>

<section id="about">
    <h2>About Me</h2>

    <p>
        I am an aspiring data analyst currently pursuing
        a Master's degree in Applied Data Analytics.
        My professional background includes more than
        a decade of experience in education, curriculum
        development, professional development, and
        data-informed decision-making. I have a bachelors degree in Early Childhood Education from          the University of Louisiana at Lafayette. I also hold a masters degree in Instructional     
        Design and Technology.
    </p>

    <p>
        I am developing my technical skills in Python,
        SQL, and R while building projects focused on
        data exploration, statistical analysis, and
        communicating actionable insights.
    </p>
</section>

<section id="skills">
    <h2>Technical Skills</h2>

    <div class="skills">
        <span class="skill">Python</span>
        <span class="skill">Pandas</span>
        <span class="skill">NumPy</span>
        <span class="skill">SQL</span>
        <span class="skill">R / RStudio</span>
        <span class="skill">Matplotlib</span>
        <span class="skill">Seaborn</span>
        <span class="skill">Data Cleaning</span>
        <span class="skill">Exploratory Data Analysis</span>
        <span class="skill">Statistical Analysis</span>
        <span class="skill">Data Visualization</span>
    </div>
</section>

<section id="projects">
    <h2>Featured Projects</h2>

    <div class="project">
        <h3>Student Performance Analysis</h3>

        <p>
            An exploratory data analysis project examining
            student performance, study time, attendance,
            and academic outcomes using Python.
        </p>

        <p><strong>Tools:</strong>
            Python, Pandas, NumPy, Matplotlib, Seaborn
        </p>

        <p>
            <a href="https://jwilson9239.github.io/student_performance_analysis/">
                View Project on GitHub
            </a>
        </p>
    </div>

    <div class="project">
        <h3>Additional Projects</h3>

        <p>
            More data analytics projects will be added
            as I continue developing my portfolio.
        </p>
    </div>
</section>

<section id="contact">
    <h2>Let's Connect</h2>

    <p>
        I welcome opportunities to connect with
        professionals and employers in data analytics.
    </p>

    <p>
        Email:
        <a href="mailto:YOUR_EMAIL">
            jwilson9239@gmail.com
        </a>
    </p>

    <p>
        LinkedIn:
        <a href="linkedin.com/jarquellwilson">
            Connect with me
        </a>
    </p>

    <p>
        GitHub:
        <a href="jarquellwilsonportfolio.com">
            View my repositories
        </a>
    </p>
</section>

<footer>
    <p>Jarquell Wilson | Data Analytics Portfolio</p>
    <p>Building skills. Exploring data. Creating insights.</p>
</footer>

</body>
</html>
