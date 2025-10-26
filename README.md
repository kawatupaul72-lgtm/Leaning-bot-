# Leaning-bot-
Education system for young people 
Perfect! 🎨 Let’s make it interactive — so the 12 pupils can use it easily in a browser.

Below is a complete HTML + JavaScript version of your Learning Assistant Web App.
It includes:
✅ A form to add book info
✅ Buttons to summarize subjects
✅ Quiz generation
✅ Progress tracking for 12 pupils

You can copy and paste this into any .html file and open it in your browser — it works offline too! 🌐


---

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Learning Assistant for Pupils</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #f2f4f8;
      color: #333;
      margin: 0;
      padding: 20px;
    }

    h1 {
      text-align: center;
      color: #0078d7;
    }

    .container {
      max-width: 700px;
      margin: auto;
      background: white;
      border-radius: 15px;
      padding: 20px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }

    label {
      font-weight: 600;
    }

    select, input, textarea, button {
      width: 100%;
      margin: 5px 0 15px;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 15px;
    }

    button {
      background: #0078d7;
      color: white;
      border: none;
      cursor: pointer;
    }

    button:hover {
      background: #005fa3;
    }

    pre {
      background: #eef2f7;
      padding: 10px;
      border-radius: 10px;
      overflow-x: auto;
      white-space: pre-wrap;
    }

    .section-title {
      margin-top: 30px;
      color: #0078d7;
    }
  </style>
</head>
<body>

  <h1>📘 Learning Assistant for 12 Pupils</h1>

  <div class="container">
    <h2 class="section-title">Add Knowledge</h2>
    <label for="subject">Subject:</label>
    <select id="subject">
      <option value="math">Math</option>
      <option value="sciencePaper1">Science Paper 1</option>
      <option value="sciencePaper2">Science Paper 2</option>
      <option value="english">English</option>
      <option value="artAndDesign">Art & Design</option>
      <option value="music">Music</option>
    </select>

    <label for="bookTitle">Book Title:</label>
    <input type="text" id="bookTitle" placeholder="Enter book title..." />

    <label for="content">Summary / Notes:</label>
    <textarea id="content" placeholder="Type short notes or summary..."></textarea>

    <button onclick="addKnowledge()">Add Knowledge</button>

    <h2 class="section-title">Summarize Subject</h2>
    <button onclick="summarize()">Generate Summary</button>
    <pre id="summaryOutput"></pre>

    <h2 class="section-title">Generate Quiz</h2>
    <button onclick="generateQuiz()">Make a Quiz</button>
    <pre id="quizOutput"></pre>

    <h2 class="section-title">Pupil Progress</h2>
    <label for="pupilId">Pupil ID (1–12):</label>
    <input type="number" id="pupilId" min="1" max="12" />

    <label for="score">Score (%):</label>
    <input type="number" id="score" placeholder="e.g., 85" />

    <button onclick="updateProgress()">Update Progress</button>
    <button onclick="viewProgress()">View All Progress</button>
    <pre id="progressOutput"></pre>
  </div>

  <script>
    class LearningAssistant {
      constructor() {
        this.subjects = {
          math: [],
          sciencePaper1: [],
          sciencePaper2: [],
          english: [],
          artAndDesign: [],
          music: []
        };
        this.pupils = Array.from({ length: 12 }, (_, i) => ({
          id: i + 1,
          name: `Pupil ${i + 1}`,
          progress: {}
        }));
      }

      addKnowledge(subject, bookTitle, content) {
        if (this.subjects[subject]) {
          this.subjects[subject].push({ bookTitle, content });
          alert(`Added: "${bookTitle}" under ${subject}`);
        } else {
          alert(`Subject "${subject}" not found.`);
        }
      }

      summarizeKnowledge(subject) {
        const books = this.subjects[subject];
        if (!books || books.length === 0) return `No knowledge found for ${subject}.`;
        const combined = books.map(b => `${b.bookTitle}: ${b.content}`).join(" ");
        return combined.split(" ").slice(0, 60).join(" ") + "...";
      }

      generateQuiz(subject, numQuestions = 3) {
        const books = this.subjects[subject];
        if (!books || books.length === 0) return `No books for ${subject}.`;
        const questions = [];
        for (let i = 0; i < numQuestions; i++) {
          const randomBook = books[Math.floor(Math.random() * books.length)];
          questions.push(`Q${i + 1}: What is the main idea of "${randomBook.bookTitle}"?`);
        }
        return questions.join("\n");
      }

      updateProgress(pupilId, subject, score) {
        const pupil = this.pupils.find(p => p.id === pupilId);
        if (!pupil) return `No pupil with ID ${pupilId}.`;
        pupil.progress[subject] = score;
        return `${pupil.name} scored ${score}% in ${subject}.`;
      }

      viewAllProgress() {
        return this.pupils
          .map(p => {
            const results = Object.entries(p.progress)
              .map(([sub, sc]) => `${sub}: ${sc}%`)
              .join(", ");
            return `${p.name} → ${results || "No progress yet"}`;
          })
          .join("\n");
      }
    }

    const assistant = new LearningAssistant();

    function addKnowledge() {
      const subject = document.getElementById("subject").value;
      const bookTitle = document.getElementById("bookTitle").value;
      const content = document.getElementById("content").value;
      if (!bookTitle || !content) return alert("Please fill all fields.");
      assistant.addKnowledge(subject, bookTitle, content);
      document.getElementById("bookTitle").value = "";
      document.getElementById("content").value = "";
    }

    function summarize() {
      const subject = document.getElementById("subject").value;
      const summary = assistant.summarizeKnowledge(subject);
      document.getElementById("summaryOutput").textContent = summary;
    }

    function generateQuiz() {
      const subject = document.getElementById("subject").value;
      const quiz = assistant.generateQuiz(subject);
      document.getElementById("quizOutput").textContent = quiz;
    }

    function updateProgress() {
      const id = parseInt(document.getElementById("pupilId").value);
      const subject = document.getElementById("subject").value;
      const score = parseInt(document.getElementById("score").value);
      if (!id || !score) return alert("Please enter pupil ID and score.");
      const result = assistant.updateProgress(id, subject, score);
      alert(result);
    }

    function viewProgress() {
      document.getElementById("progressOutput").textContent = assistant.viewAllProgress();
    }
  </script>
</body>
</html>


---

🧩 What This Web App Can Do:

✅ Add and store book notes for each subject
✅ Generate short summaries
✅ Create quizzes for quick review
✅ Track and display progress for all 12 pupils


---

Would you like me to add a feature for saving data, so that even after closing the page the books and progress are remembered (using browser storage)?

