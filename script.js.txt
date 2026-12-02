const quizQuestions = [
    {
        question: "What is the capital of France?",
        answer: "paris"
    },
    {
        question: "Which planet is known as the Red Planet?",
        answer: "mars"
    },
    {
        question: "What is 5 + 7?",
        answer: "12"
    },
    {
        question: "Which language is used to create web pages?",
        answer: "html"
    },
    {
        question: "What does CSS stand for?",
        answer: "cascading style sheets"
    }
];
function runQuiz() {
    let score = 0;
    for (let i = 0; i < quizQuestions.length; i++) {
        let userAnswer = prompt(quizQuestions[i].question);
        userAnswer = (userAnswer || "").toLowerCase().trim();
        if (userAnswer === quizQuestions[i].answer) {
            score++;
            alert("Correct! Well done.");

        } else {
            alert("Wrong answer! The correct answer is: "
                + quizQuestions[i].answer);
        }
    }
    alert("Quiz Over! Your final score is "
        + score + " out of " + quizQuestions.length);
}
runQuiz();
