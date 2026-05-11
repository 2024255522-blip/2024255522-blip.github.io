<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TPT251 Principles of Transport Quiz</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f4f9; display: flex; justify-content: center; padding: 20px; }
        #quiz-container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); max-width: 600px; width: 100%; }
        .user-info { color: #e67e22; font-weight: bold; font-size: 14px; border-bottom: 1px solid #eee; padding-bottom: 10px; margin-bottom: 15px; text-align: right; }
        h1 { color: #2c3e50; font-size: 24px; margin-bottom: 10px; }
        #progress { color: #7f8c8d; margin-bottom: 20px; font-weight: bold; }
        #question { font-size: 18px; margin-bottom: 20px; color: #34495e; }
        .btn { display: block; width: 100%; padding: 12px; margin: 8px 0; border: 2px solid #3498db; background: white; color: #3498db; border-radius: 8px; cursor: pointer; font-size: 16px; transition: 0.3s; text-align: left; }
        .btn:hover { background: #3498db; color: white; }
        #feedback { margin-top: 20px; font-weight: bold; padding: 10px; border-radius: 5px; display: none; }
        .correct { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .wrong { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        #next-btn { margin-top: 20px; padding: 10px 20px; background: #2ecc71; color: white; border: none; border-radius: 5px; cursor: pointer; display: none; width: 100%; font-size: 16px; }
    </style>
</head>
<body>

<div id="quiz-container">
    <div class="user-info">Kamrul Part4 single, 011-23165926</div>
    <h1>TPT251: Principles of Transport</h1>
    <div id="progress">Question 1 of 40</div>
    <div id="question">Loading...</div>
    <div id="options"></div>
    <div id="feedback"></div>
    <button id="next-btn" onclick="nextQuestion()">Next Question</button>
</div>

<script>
    const questions = [
        {q: "According to J. Gubbins, transport services are defined as:", o: ["Movement of info", "Taking people/goods to required places", "Construction of roads", "Marketing logs"], a: 1},
        {q: "Which of the following is 'Private Transport'?", o: ["Public bus", "Grab car (Public use)", "Personal car owned by individual", "LRT train"], a: 2},
        {q: " 'Place Utility' in transport refers to:", o: ["Time availability", "Value added by moving to higher demand location", "Terminal aesthetics", "Warehousing cost"], a: 1},
        {q: "Components of a transport system: Infrastructure, Vehicles, Operations, and:", o: ["Profits", "Regulations", "Users", "Marketing"], a: 2},
        {q: "Ease with which a location can be reached from other locations is:", o: ["Mobility", "Accessibility", "Connectivity", "Proximity"], a: 1},
        {q: "Primary purpose of transport is to overcome:", o: ["Space and physical constraints", "Fuel prices", "Competition", "Paperwork"], a: 0},
        {q: "Who developed Incoterms?", o: ["United Nations", "International Chamber of Commerce (ICC)", "WTO", "Ministry of Transport"], a: 1},
        {q: "Purpose of Incoterms:", o: ["Set prices", "Define responsibilities (risk/cost)", "List prohibited goods", "Regulate vessel speed"], a: 1},
        {q: " 'Load Factor' measures:", o: ["Speed", "Engine weight", "Efficiency of capacity utilization", "Number of drivers"], a: 2},
        {q: "LRT is characterized as:", o: ["Intercity travel", "Urban passenger transport on tracks", "Bulk cargo transport", "Pipeline transport"], a: 1},
        {q: "Monorails are unique because they:", o: ["Two parallel tracks", "Sea environments", "Single rail support", "International freight"], a: 2},
        {q: "Demurrage is a charge when:", o: ["Early arrival", "Failure to load/unload in time", "Speeding", "Lost package"], a: 1},
        {q: "Passenger Kilometer is calculated by:", o: ["Passengers x Distance", "Cost / Passengers", "Weight + Vehicle", "Time / Destination"], a: 0},
        {q: "Ship owners use 'Flag of Convenience' for:", o: ["Patriotism", "Lower taxes/strictness", "Domestic only", "Higher speed"], a: 1},
        {q: "Cabotage Policy in Malaysia refers to:", o: ["Foreign ships anywhere", "Reserving domestic shipping for local ships", "Air travel priority", "Tax on cruises"], a: 1},
        {q: " 'Last-mile delivery' is:", o: ["Factory to warehouse", "Port to port", "Final leg to consumer", "Return of goods"], a: 2},
        {q: "Example of last-mile delivery in Malaysia:", o: ["Container ship", "J&T delivering a parcel", "International flight", "Timber train"], a: 1},
        {q: " 'Geographic Specialization' means:", o: ["Regions produce everything", "Regions focus on strengths and trade", "Rural transport cost", "Pipeline replacement"], a: 1},
        {q: "Economic benefit of transport improvement:", o: ["Increased property values", "Less social interaction", "Political borders", "Fewer vehicles"], a: 0},
        {q: "Parcel Lockers are used for:", o: ["Chemical storage", "24/7 convenient pickup", "Bike repair", "Container weighing"], a: 1},
        // T/F Questions
        {q: "(T/F) Public transport is operated by an individual for personal use.", o: ["True", "False"], a: 1},
        {q: "(T/F) Transport is a core component of economic and social systems.", o: ["True", "False"], a: 0},
        {q: "(T/F) 'Time Utility' means having a product available when needed.", o: ["True", "False"], a: 0},
        {q: "(T/F) Infrastructure includes roads, tracks, and terminals.", o: ["True", "False"], a: 0},
        {q: "(T/F) Mobility refers to the physical movement of people/goods.", o: ["True", "False"], a: 0},
        {q: "(T/F) Incoterms stand for 'International Commercial Terms'.", o: ["True", "False"], a: 0},
        {q: "(T/F) A load factor of 100% means the vehicle is half empty.", o: ["True", "False"], a: 1},
        {q: "(T/F) LRT helps reduce urban traffic congestion.", o: ["True", "False"], a: 0},
        {q: "(T/F) Monorails are used for heavy intercity freight.", o: ["True", "False"], a: 1},
        {q: "(T/F) Demurrage encourages efficient turn-around of equipment.", o: ["True", "False"], a: 0},
        {q: "(T/F) Cabotage policy protects the local shipping industry.", o: ["True", "False"], a: 0},
        {q: "(T/F) Last-mile delivery is often the most expensive part of supply chain.", o: ["True", "False"], a: 0},
        {q: "(T/F) 'Flag of Convenience' ships are always in the owner's home country.", o: ["True", "False"], a: 1},
        {q: "(T/F) Passenger kilometer measures volume of passenger traffic.", o: ["True", "False"], a: 0},
        {q: "(T/F) Transport does not play a role in political stability.", o: ["True", "False"], a: 1},
        {q: "(T/F) Real-time tracking is part of modern last-mile delivery.", o: ["True", "False"], a: 0},
        {q: "(T/F) Pipelines are used primarily for moving passengers.", o: ["True", "False"], a: 1},
        {q: "(T/F) Efficient transport allows distant competitors to enter markets.", o: ["True", "False"], a: 0},
        {q: "(T/F) Operations involve management of flow of goods/info.", o: ["True", "False"], a: 0},
        {q: "(T/F) Pos Malaysia lockers are an urban logistics solution.", o: ["True", "False"], a: 0}
    ];

    let currentIdx = 0;
    let score = 0;

    function loadQuestion() {
        const qData = questions[currentIdx];
        document.getElementById("progress").innerText = `Question ${currentIdx + 1} of ${questions.length}`;
        document.getElementById("question").innerText = qData.q;
        const optionsDiv = document.getElementById("options");
        optionsDiv.innerHTML = "";
        document.getElementById("feedback").style.display = "none";
        document.getElementById("next-btn").style.display = "none";

        qData.o.forEach((opt, index) => {
            const button = document.createElement("button");
            button.innerText = opt;
            button.className = "btn";
            button.onclick = () => selectAnswer(index);
            optionsDiv.appendChild(button);
        });
    }

    function selectAnswer(index) {
        const qData = questions[currentIdx];
        const feedback = document.getElementById("feedback");
        feedback.style.display = "block";
        const buttons = document.querySelectorAll(".btn");
        buttons.forEach(btn => btn.disabled = true);

        if (index === qData.a) {
            score++;
            feedback.innerText = "Correct! ✅";
            feedback.className = "correct";
        } else {
            feedback.innerText = "Wrong! ❌ The correct answer was: " + qData.o[qData.a];
            feedback.className = "wrong";
        }
        document.getElementById("next-btn").style.display = "block";
    }

    function nextQuestion() {
        currentIdx++;
        if (currentIdx < questions.length) {
            loadQuestion();
        } else {
            document.getElementById("quiz-container").innerHTML = `
                <div class="user-info">Kamrul Part4 single, 011-23165926</div>
                <h1>Quiz Finished!</h1>
                <p style='font-size: 20px;'>Your Score: ${score} / ${questions.length}</p>
                <button class='btn' onclick='location.reload()'>Restart Quiz</button>`;
        }
    }

    loadQuestion();
</script>

</body>
</html>
