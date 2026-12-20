## Audience
**Recruiters**: They will likely skim it for a couple of minutes. Therefore, they should be able to get an surface-level understanding of my qualifications in that timeframe.

**Colleagues** **(Engineers)**: This audience will likely spend a lot more time scrutinizing my code and qualifications. This means they should be able to easily access expanded qualifications and projects to get more information. They may also look into the repository behind the portfolio website or any projects listed, so those will need to be clean.

**Clients**: For contract gigs, clients will want to know more about the projects and my capabilities, what I am willing to charge, and historically how much I have charged in the past for these projects. This is more of a nice-to-have since I would rather not do contract work be W2 employed.

## Stories
### UI/UX - Navigation Panel (Must)
As an user, I want to be able to navigate easily between pages, so there should be top or side navigation panel is easy to read and navigate, so that I can smoothly explore the candidate's portfolio.
1. Navigation panel contains the following hyperlinks:
	1. Home
	2. Biography
	3. Experience: when hovered/clicked, it shows a dropdown detailing "Roles", "Projects", "Education"
	4. Contact
	5. Download Resume
	6. Minigame
### UI/UX - Dashboard Landing (Home) Page. (Could)
As an user, I want the landing page of this website to be a dashboard summarizing who the candidate is, including an abstract generalizing who they are, their most recent project, their current role, so that I get a quick overview who the candidate is.
1. Dashboard will consist of these sections, each designed to be minimal:
	1. Who I am: a quick paragraph about my background and what type of work I am looking for.
	2. Current/most-recent role: a snippet taken straight from my resume that details the current or most recent role.
	3. Skills and languages: Lists strongest languages, frameworks, development patterns.
### UI/UX - Biography page (Should)
As a visitor, I want to be able to learn more about the candidate and their motivations for their position, so that I can gauge whether this candidate is a good culture fit.
1. Sections included on this page
	1. Background: How the candidate got into computer science and development.
	2. Desired Roles: What roles the candidates wants to get into
	3. Hobbies: More on the fun side, this section should be expandable, and by default collapsed.
2. If the Home dashboard is not implemented, this will be the landing page.
### UI/UX - Experience -> Roles page (Must)
As an user, I want to be able to view the candidate's work experience on a "Roles" page, so that I get a detailed understanding of their professional experience.
1. Page will contain expandable section headers
2. Headers will contain the following information
	1. Job Title
	2. Company
	3. Timeframe (month yyyy - month yyyy)
	4. Location
3. When expanded, the job functions and details are listed, pretty much ripped straight from the candidate's resume. Also should display contact information of the company.
4. Button to visit the organization website if it is available
5. Roles are ordered from most recent to oldest.
6. The first listed role is automatically expanded
7.  Accordion style expansion, AKA only one section can be expanded at once. Expanding one will collapse the other.
### UI/UX - Experience -> Projects page (Must)
As an user, I want to be able to view the candidate's projects on a "Projects" page, so that I get a detailed understanding of their role in various projects.
1. Page will contain expandable section header
2. Headers will contain the following information
	1. Icon of the organization
	2. Project Name
	3. Timeframe (month yyyy)
	4. Location/University
3. When expanded,
	1. the job functions and details are listed, pretty much ripped straight from the candidate's resume. 
	2. Will list project resources, which can include websites, documents, repositories
4. Ordered from most recent project to oldest
5. First listed project is expanded
6. Accordion style expansion, AKA only one section can be expanded at once. Expanding one will collapse the other.
### UI/UX - Experience -> Education page (Must)
As a visitor of the portfolio, I want to be able to view the candidate's education, so that I get an understanding of their academic performance, achievements, and extracurriculars.
1. Placed at the top of the page is a school logo
2. The following sections are available
	1. Overview: details school name, degrees (minors and majors), years, location, GPA, Graduated? (downloadable transcript could go here)
	2. Notable courses:
		1. Expandable headers, headers contain the course number (e.g. CSCI-112), name
		2. When expanded, the details of the course and any relevant resources are found including repo links, documents.
		3. Ordered by department (e.g. CSCI or MATH), then by course number
	3. Recognitions
		1. Lists out each recognition given out such as honor societies, president lists, etc.
	4. Extracurriculars
		1. Expandable headers, headers contain extracurricular name and semester (e.g Spring 2025)
		2. When expanded, general description of the extracurricular is shown. No resources needed.
### UI/UX - Contact page/form (Must)
As a recruiter, I want to contact the candidate using a "Contact" form, so that I can have any questions answered.
1. Form includes the following fields mimicking an email
	1. Subject: short textfield (Required)
	2. Body: Long textfield (Required)
	3. Your email: Short textfield (Optional if "Your Phone" has response)
	4. Your phone: Short textfield (Optional if "Your Email" has response)
2. Button at the bottom of the page for submission.
3. Once a submission is successfully made, the page redirected to a page verifying the submitted form.
4. Once a submission is successfully made, an email is sent with the provided information to an environment defined email found in AWS configurations.
5. If a submission is invalid and the user attempts to submit, maintain the inputted text and report the issues in a red banner above the form.
	1. All validations must happen at the API layer.
### API - Contact page/form data sanitization (Must)
As a developer, I want to ensure property security measures are put into place for each input field, so that injection attempts are ignored.
1. Ensure that each field is inserted into SQL queries via parameterizing (Drizzle)
2. Encode the output when it is displayed (React)
3. Strip any line breaks from anything that goes into the email.
### API - Contact page/form data validation (Must)
As a developer, I want to ensure that input data is in the correct format, so that the database is clean.
1. For the "Your email" field, using a regex, ensure that the input text is in a valid email format (\*@\*.\*). Use Zod's built-in email check.
	1. Ensure the email is normalized when inserted into the database, primarily stripping white space off the ends.
2. For the "Your phone" field, using a regex, ensure that the text is in a valid phone number format.
	1. Ensure that the data data is normalized into a single format when inserted into the database.
3. If a submission is invalid, maintain the inputted text and report the issues in a red banner above the form.
	1. All validations should happen at the API layer
### SPIKE - Contact page/form Spam Blocking (Must)
As a developer, I want to ensure that spam preventions are put in place, so that a bot or malicious actor can't send thousands of emails.
1. Research strategies such as honeypot fields, or limiting excess requests.
2. Create an implementation story
### SPIKE - Minigame (Should)
As a developer, I want to decide which minigame is feasible to implement and very fun to play, so that visitor's of my website are not just bored out of their mind sifting through my portfolio.
1. Research canvas-based games and their limitations
2. Minigame must be creative, cannot copy something that already exists.
3. Timebox: 2 hours
## Non-Functional Requirements
1. Accessibility: [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/)
2. Cost: < $5 a month
3. Security Guidelines
	1. No secrets in the repository
	2. Secrets will be found in AWS Secret manager
	3. Input data will be sanitized and validated
4. CI: Under 3 minutes
5. Lighthouse Metric: >= 90
