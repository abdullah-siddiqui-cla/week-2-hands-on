# Exercise 3: HTML Tables, Forms, and Semantic Elements

## Instructions
Create an HTML page that demonstrates your understanding of tables, forms, and semantic HTML elements.

## Requirements

### 1. Document Structure
- Create a proper HTML5 document with `<!DOCTYPE html>`
- Include `<html>`, `<head>`, and `<body>` tags
- Add a title in the `<head>` section: "Course Registration Form"

### 2. Semantic HTML Layout
Use semantic elements to structure your page:
- `<header>` for the page header
- `<main>` for main content
- `<article>` for the main article
- `<aside>` for sidebar content (optional)
- `<footer>` for the footer

### 3. Header Section
- In the `<header>`, add:
  - An `<h1>` heading: "Web Development Bootcamp"
  - A `<nav>` with links to: Home, Courses, Register, Contact

### 4. Table Section
Create a section with an `<h2>` heading: "Available Courses"

Create a table with the following structure:
- Table headers: Course Name, Duration, Instructor, Price
- At least 4 rows of course data
- Include a `<caption>` for the table
- Use `<thead>`, `<tbody>`, and `<tfoot>` elements
- In the `<tfoot>`, add a row showing "Total Courses: 4"

Example courses:
- HTML & CSS Basics (4 weeks, John Smith, $299)
- JavaScript Fundamentals (6 weeks, Jane Doe, $399)
- React Development (8 weeks, Mike Johnson, $499)
- Full Stack Bootcamp (12 weeks, Sarah Williams, $999)

### 5. Registration Form
Create a form section with an `<h2>` heading: "Register for a Course"

The form should include:

**Personal Information:**
- First Name (text input, required)
- Last Name (text input, required)
- Email (email input, required)
- Phone Number (tel input)
- Date of Birth (date input)

**Course Selection:**
- Course dropdown/select (required) with options:
  - Select a course...
  - HTML & CSS Basics
  - JavaScript Fundamentals
  - React Development
  - Full Stack Bootcamp

**Additional Information:**
- Experience Level (radio buttons, required):
  - Beginner
  - Intermediate
  - Advanced
- Preferred Learning Method (checkboxes, at least one required):
  - Online
  - In-person
  - Hybrid
- Comments/Questions (textarea, 5 rows)

**Form Actions:**
- Submit button
- Reset button

### 6. Contact Information Table
Create a section with an `<h2>` heading: "Contact Information"

Create a simple table with 2 columns:
- Left column: Contact Method
- Right column: Details
- Include rows for: Email, Phone, Address, Office Hours

### 7. Footer
- Add a `<footer>` with:
  - A paragraph: "© 2024 Web Development Bootcamp. All rights reserved."
  - A link to a privacy policy page (can be #privacy)
  - A link to terms of service (can be #terms)

## Bonus Points
- Add `placeholder` attributes to form inputs
- Add `label` elements for all form inputs (properly associated)
- Use `fieldset` and `legend` to group related form fields
- Add form validation attributes (required, min, max, pattern where appropriate)
- Add comments explaining your form structure

## Submission
Save your file as `exercise-3.html` and ensure all form elements are properly structured and accessible.
