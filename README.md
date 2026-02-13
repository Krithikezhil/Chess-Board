♟️ Chess Board UI

A structured chessboard interface built using pure HTML and CSS.
This project demonstrates strong understanding of table layout design and advanced CSS selector logic using nth-child() to dynamically generate the alternating square pattern.

🔗 Live Demo

👉 https://krithikezhil.github.io/Chess-Board/

📌 Project Overview

This project recreates a standard 8×8 chessboard using semantic HTML and clean CSS styling.
Instead of manually assigning classes to each square, the alternating black and white pattern is generated using positional CSS selectors.

This approach keeps the HTML minimal and the styling scalable.

🧠 Concepts Demonstrated

HTML table structure

CSS nth-child() selector logic

Positional styling techniques

Clean separation of structure and presentation

Box model consistency

Static website deployment using GitHub Pages

🛠 Technologies Used

HTML5

CSS3

GitHub Pages (Deployment)

💡 Implementation Details

The alternating board pattern is created using positional selectors:
tr:nth-child(odd) td:nth-child(even)
tr:nth-child(even) td:nth-child(odd)

This ensures:

Cleaner markup

No repetitive class usage

Maintainable and readable styling

Logical layout control

🚀 Future Enhancements

Add Unicode chess pieces

Add hover highlighting effects

Make the board responsive

Convert into a fully playable chess game using JavaScript

👨‍💻 Author

Krithik Ezhilarasan
Web Development Student
Focused on building strong front-end fundamentals and progressively expanding into full-stack development.
