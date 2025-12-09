# Python Quiz Game 🎯

A simple and interactive quiz application built with Python using Tkinter GUI framework. Test your knowledge with a multi-choice question quiz!

## Features ✨

- **Interactive GUI**: User-friendly graphical interface built with Tkinter
- **Multiple Choice Questions**: Select from various options for each question
- **Score Tracking**: Automatic calculation of correct and incorrect answers
- **JSON-based Questions**: Questions and answers stored in a JSON file for easy customization
- **Result Display**: View your final score and performance metrics at the end of the quiz

## Requirements 📋

- Python 3.x
- Tkinter (usually comes with Python)
- No additional external dependencies required

## Installation 🚀

1. Clone the repository:
```bash
git clone https://github.com/MANMOHAN14/Python_quiz_game.git
cd "quiz game"
```

2. Ensure you have Python 3 installed:
```bash
python3 --version
```

## Usage 🎮

Run the quiz application:
```bash
python3 quiz.py
```

The application will open a GUI window where you can:
1. View each question one at a time
2. Select an option from the radio buttons
3. Click "Next" to proceed to the next question
4. Click "Exit" to quit the application
5. View your final score at the end

## Project Structure 📁

```
quiz game/
├── quiz.py           # Main application file with GUI logic
├── data.json         # Questions, options, and answers
├── main.py           # Additional utility or entry point
└── README.md         # This file
```

## How It Works 🔧

1. **quiz.py**: Contains the `Quiz` class that handles:
   - GUI creation and display
   - Question rendering
   - Option selection and validation
   - Score calculation
   - Result display

2. **data.json**: Stores:
   - Questions array
   - Correct answers array (indexed by option)
   - Options array (with 4 choices per question)

## Customizing Questions 📝

To add your own questions, edit `data.json`:

```json
{
  "question": [
    "Your Question 1?",
    "Your Question 2?"
  ],
  "answer": [
    1,
    2
  ],
  "options": [
    [
      "Option 1",
      "Option 2",
      "Option 3",
      "Option 4"
    ],
    [
      "Option 1",
      "Option 2",
      "Option 3",
      "Option 4"
    ]
  ]
}
```

**Note**: Answer indices are 0-based (0 = first option, 1 = second option, etc.)

## Sample Questions 📚

The default quiz includes questions about India:
- Capital cities
- Geographical facts
- Historical landmarks

## Author 👤

**MANMOHAN14**

## License 📄

This project is open source and available on GitHub.

## Contributing 🤝

Feel free to fork this repository and submit pull requests for any improvements or new features!

## Future Enhancements 🚀

- [ ] Add more question categories
- [ ] Implement difficulty levels
- [ ] Add timer functionality
- [ ] Database integration for questions
- [ ] User authentication and score history
- [ ] Multi-language support

---

Enjoy the quiz! Good luck! 🍀

## Screenshot

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

