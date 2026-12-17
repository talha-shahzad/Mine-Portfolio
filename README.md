<div align="center">

# Mine-Portfolio

**A static personal portfolio website built with plain HTML and CSS.**

An early project: a multi-page site covering my background, education, skills and projects. There is no framework and no build step.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

## Pages

| Page | Contents |
| --- | --- |
| `index.html` | Welcome screen. Click the image to enter the site. |
| `Home.html` | Header, navigation bar, interests, and a profile image that tilts toward the mouse. |
| `About.html` | Introduction and achievements. |
| `Education.html` | Matriculation, FSc and Computer Science studies. |
| `Projects.html` | Skills cards and image links to project repositories. |
| `Contact.html` | Contact form (front end only, it does not send messages). |

Every page shares the same navigation bar and footer. Each page has its own stylesheet in `CSS/`, with CSS animations and `@media` rules.

## Viewing the site

```bash
git clone https://github.com/talha-shahzad/Mine-Portfolio.git
cd Mine-Portfolio
```

Open `index.html` in a browser. No server or install is needed.

## Project structure

```
index.html, Home.html, About.html,
Education.html, Projects.html, Contact.html   pages
CSS/                                          one stylesheet per page
Images/                                       photos, logos and icons
```
