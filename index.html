<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Simulator E-Guvernare (Mobile)</title>
    <style>
        /* --- Setări Generale (Dark Mode) --- */
        body { 
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; /* Font nativ Apple */
            background-color: #121212; 
            color: #e0e0e0; 
            line-height: 1.5; 
            margin: 0; 
            padding: 15px; /* Padding mai mic pentru margini de telefon */
            -webkit-text-size-adjust: 100%; /* Previne auto-zoom pe iOS */
        }

        h1 { 
            text-align: center; 
            color: #90caf9; 
            font-size: 1.5rem; /* Titlu puțin mai mic pe mobil */
            margin-bottom: 20px;
            margin-top: 10px;
        }

        /* --- Container Întrebări --- */
        .quiz-container { 
            background: #1e1e1e; 
            padding: 15px; 
            border-radius: 12px; /* Colțuri mai rotunjite stil iOS */
            box-shadow: 0 4px 15px rgba(0,0,0,0.4); 
            border: 1px solid #333;
            max-width: 800px;
            margin: 0 auto;
        }

        .question-block { 
            margin-bottom: 30px; 
            padding-bottom: 20px; 
            border-bottom: 1px solid #333; 
        }

        .question-block:last-child {
            border-bottom: none;
        }

        .question-text { 
            font-weight: 600; 
            margin-bottom: 15px; 
            font-size: 1.1rem; 
            color: #ffffff;
            line-height: 1.4;
        }

        /* --- Opțiuni de Răspuns (Stil Card) --- */
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .options label { 
            display: flex; /* Flexbox pentru aliniere radio + text */
            align-items: flex-start;
            padding: 12px 10px; 
            border-radius: 8px; 
            background-color: #2c2c2c; /* Fiecare opțiune are fundalul ei */
            transition: background 0.2s, transform 0.1s; 
            border: 1px solid #444;
            cursor: pointer;
            -webkit-tap-highlight-color: transparent; /* Scoate highlight-ul gri pe iOS */
        }

        .options label:active {
            transform: scale(0.98); /* Efect subtil de apăsare */
            background-color: #383838;
        }

        /* Input Radio customizat pentru aliniere */
        .options input[type="radio"] {
            margin-right: 12px;
            margin-top: 5px; /* Aliniat cu prima linie de text */
            transform: scale(1.3); /* Radio button puțin mai mare */
            accent-color: #2196f3; /* Culoarea bulinei pe suport nativ */
            flex-shrink: 0; /* Previne turtirea butonului */
        }

        /* --- Butonul de Verificare --- */
        .btn { 
            display: block; 
            width: 100%; 
            padding: 16px; 
            background-color: #2196f3; 
            color: white; 
            text-align: center; 
            border: none; 
            border-radius: 12px; /* Rotunjire iOS */
            cursor: pointer; 
            font-size: 1.1rem; 
            font-weight: bold;
            margin-top: 25px;
            margin-bottom: 30px; /* Spațiu jos pentru scroll */
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
            -webkit-appearance: none; /* Resetare stil buton iOS */
        }

        .btn:active { 
            background-color: #1976d2; 
            transform: translateY(2px);
        }

        /* --- Rezultate --- */
        .result-box { 
            margin-top: 20px; 
            padding: 20px; 
            background-color: #263238; 
            border: 1px solid #37474f; 
            border-radius: 12px; 
            display: none; 
            text-align: center; 
            font-size: 1.3em; 
            font-weight: bold; 
            color: #80cbc4;
        }
        
        /* --- Validare --- */
        .correct-answer { 
            background-color: #1b5e20 !important; 
            color: #fff; 
            border-color: #4caf50 !important; 
        }

        .wrong-answer { 
            background-color: #b71c1c !important; 
            color: #fff; 
            border-color: #ef5350 !important; 
        }

        /* Ajustare text în interiorul label-urilor validate */
        .correct-answer input, .wrong-answer input {
            accent-color: white;
        }

    </style>
</head>
<body>

    <h1>Simulator Grile E-Guvernare</h1>
    
    <div class="quiz-container" id="quiz">
        </div>

    <button class="btn" onclick="checkAnswers()">Verifică Răspunsurile</button>
    <div class="result-box" id="result"></div>

<script>
    const questions = [
        {
            q: "1. Guvernarea electronică are ca trăsătură:",
            options: [
                "a. paradigma funcțională: creșterea gradului de participare politică a cetățenilor și creșterea eficienței aparatului administrativ",
                "b. paradigma operațională",
                "c. paradigma informațională",
                "d. comunicarea și difuzarea informațiilor"
            ],
            correct: 0
        },
        {
            q: "2. Guvernarea electronică are ca obiectiv:",
            options: [
                "a. coerența datelor",
                "b. neredundanța datelor",
                "c. prestarea serviciilor publice pentru cetățeni și mediul de afaceri prin mijloace electronice",
                "d. accesul partajat la date"
            ],
            correct: 2
        },
        {
            q: "3. Obiectivul guvernării electronice este:",
            options: [
                "a. stabilirea canalelor de comunicare între instituțiile statului",
                "b. analiza datelor economice ale firmelor",
                "c. dezvoltarea mediului de afaceri",
                "d. dezvoltarea infrastructurii informaționale de stat"
            ],
            correct: 3
        },
        {
            q: "4. Componentele guvernării electronice sunt:",
            options: ["a. G2D", "b. G2C", "c. G2H", "d. G2A"],
            correct: 1
        },
        {
            q: "5. Componentele guvernării electronice sunt:",
            options: ["a. G2N", "b. G2F", "c. G2B", "d. G2A"],
            correct: 2
        },
        {
            q: "6. Componentele guvernării electronice nu sunt:",
            options: ["a. G2E", "b. G2G", "c. G2C", "d. G2A"],
            correct: 3
        },
        {
            q: "7. Componentele guvernării electronice nu sunt:",
            options: ["a. G2B", "b. G2D", "c. G2C", "d. G2G"],
            correct: 1
        },
        {
            q: "8. Aplicațiile e-Guvernare nu cuprind:",
            options: [
                "a. plata impozitelor și taxelor",
                "b. plată amenzi",
                "c. informații despre drepturile consumatorilor",
                "d. achiziție asigurări de viață"
            ],
            correct: 3
        },
        {
            q: "9. Aplicațiile e-Guvernare nu cuprind:",
            options: [
                "a. rezervare bilete de tratament",
                "b. achiziții publice",
                "c. registre online",
                "d. portaluri de informații"
            ],
            correct: 0
        },
        {
            q: "10. Furnizarea de informații și servicii publice prin mijloace electronice are ca principii:",
            options: [
                "a. acces diferențiat pentru persoanele cu handicap",
                "b. controlul investițiilor realizate de mediul de afaceri",
                "c. monitorizarea acordării burselor de studiu",
                "d. garantarea protejării secretului datelor cu caracter personal"
            ],
            correct: 3
        },
        {
            q: "11. Interacțiunea dintre autoritățile administrației publice și cetățeni poate fi:",
            options: [
                "a. anuală",
                "b. semestrială",
                "c. bidirecțională",
                "d. ori de câte ori apar modificări legislative"
            ],
            correct: 2
        },
        {
            q: "12. Interacțiunea unidirecțională dintre administrația publică și cetățeni nu permite:",
            options: [
                "a. transmiterea documentelor prin mijloace electronice",
                "b. accesul la formularele administrative",
                "c. accesul la informațiile furnizate de autorități",
                "d. listarea la imprimantă a formularelor administrative"
            ],
            correct: 0
        },
        {
            q: "13. Interacțiunea bidirecțională dintre cetățeni și administrația publică asigură:",
            options: [
                "a. depunerea documentelor prin servicii de curierat",
                "b. depunerea documentelor la ghișeul autorităților publice",
                "c. transmiterea documentelor prin poștă",
                "d. transmiterea documentelor prin mijloace electronice"
            ],
            correct: 3
        },
        {
            q: "14. Portalul www.e-guvernare.ro nu conține:",
            options: ["a. Ghiseul.ro", "b. Depunere declarații ANAF", "c. REVISAL", "d. SEAP"],
            correct: 2
        },
        {
            q: "15. Portalul www.e-guvernare.ro nu conține:",
            options: ["a. Spațiul privat virtual", "b. Achiziții publice", "c. Extras carte funciară", "d. My SMIS"],
            correct: 0
        },
        {
            q: "16. Portalul www.e-guvernare.ro nu conține:",
            options: [
                "a. e-Justice",
                "b. Programări online Pașapoarte",
                "c. Registrul național al instituțiilor publice din România",
                "d. Autorizații transport"
            ],
            correct: 1
        },
        {
            q: "17. Portalul www.e-guvernare.ro nu conține:",
            options: [
                "a. Autorizații transport",
                "b. My SMIS",
                "c. Depunere declarații ANAF",
                "d. Rovinieta online"
            ],
            correct: 3
        },
        {
            q: "18. Alegeți varianta corectă:",
            options: [
                "a. Ghiseul.ro permite numai plăți cu autentificare",
                "b. Ghiseul.ro permite numai plăți fără autentificare",
                "c. Ghiseul.ro permite plăți fără autentificare",
                "d. Ghiseul.ro permite și plăți în numerar"
            ],
            correct: 2
        },
        {
            q: "19. Prin sistemul eTax se pot plăti:",
            options: [
                "a. impozite și taxe locale",
                "b. impozite și taxe la bugetul de stat",
                "c. impozitul pe venitul microîntreprinderilor",
                "d. impozitul pe profit al agenților economici"
            ],
            correct: 0
        },
        {
            q: "20. Prin sistemul eTax plățile online pot fi efectuate:",
            options: [
                "a. numai de persoane fizice",
                "b. de persoane fizice sau juridice",
                "c. numai de persoane juridice",
                "d. către bugetul de stat și local"
            ],
            correct: 1
        },
        {
            q: "21. Sistemul eTax:",
            options: [
                "a. nu oferă informații privind impozitele și taxele locale datorate",
                "b. nu permite vizualizarea sumelor datorate bugetului local de către contribuabilii – persoane fizice",
                "c. nu permite vizualizarea sumelor datorate bugetului local de către contribuabilii – persoane juridice",
                "d. este accesibil în orice moment"
            ],
            correct: 3
        },
        {
            q: "22. Participanții într-un proces de guvernare electronică nu pot fi:",
            options: [
                "a. persoanele fizice din țara respectivă",
                "b. persoanele juridice din țara respectivă",
                "c. statul, guvernul, companiile private",
                "d. obligați să efectueze numai plăți online"
            ],
            correct: 3
        },
        {
            q: "23. Alegeți varianta incorectă pentru e-guvernare:",
            options: [
                "a. reprezintă procesul de reinvenție a sectorului public prin digitalizare și tehnici noi de management a informației",
                "b. sensul implementării guvernării electronice este de la cetățean către stat",
                "c. optimizează timpul de prestare a serviciilor publice",
                "d. asigură informarea asupra proiectelor de lege aflate în discuție"
            ],
            correct: 1
        },
        {
            q: "24. Sistemul Electronic Național:",
            options: [
                "a. este accesibil la adresa e-guvernare.ro",
                "b. este un sistem informatic de utilitate privată",
                "c. are obiectivul de a asigura accesul la informații publice și private",
                "d. asigură informații numai la cerere"
            ],
            correct: 0
        },
        {
            q: "25. Asigurarea accesului la Internet a persoanelor în vârstă sau cu dizabilități presupune:",
            options: [
                "a. elaborarea de standarde privind învățământul la distanță",
                "b. dezvoltarea unui cod de conduită pentru furnizorii de servicii Internet",
                "c. standarde ce definesc structura, design-ul și conținutul paginilor web",
                "d. un set de standarde și proceduri de audit a securității sistemelor informatice"
            ],
            correct: 2
        },
        {
            q: "26. SEAP nu implementează proceduri de achiziții publice de tipul:",
            options: [
                "a. achiziție directă",
                "b. cerere de ofertă",
                "c. licitație simplă",
                "d. licitație închisă"
            ],
            correct: 3
        },
        {
            q: "27. Avantajele aplicației SEAP:",
            options: [
                "a. proceduri de aprobare și alocare a fondurilor publice",
                "b. furnizarea de informații publice privind oferta câștigătoare",
                "c. proceduri de lucru nestandardizate",
                "d. reguli stricte de participare a furnizorilor"
            ],
            correct: 1
        },
        {
            q: "28. Aplicația SEAP nu asigură:",
            options: [
                "a. transparența și eficiența procesului de achiziție cu fonduri publice",
                "b. descrierea produselor",
                "c. informații referitoare la organizatorul licitației",
                "d. integrarea cu sistemul ERP al participanților la achizițiile publice"
            ],
            correct: 3
        },
        {
            q: "29. Alegeți varianta corectă:",
            options: [
                "a. achizițiile publice reprezintă servicii publice destinate persoanelor juridice",
                "b. nu se poate generaliza facturarea electronică la nivelul UE",
                "c. serviciile nu pot fi accesibile când călătorim sau locuim parțial în alt stat",
                "d. accesul la biblioteci publice (cataloage on-line și instrumente de căutare) nu este un serviciu public"
            ],
            correct: 0
        },
        {
            q: "30. Guvernarea electronică:",
            options: [
                "a. nu asigură creșterea nivelului de pregătire a angajaților publici în domeniul TIC",
                "b. crește timpul de acces la resursele publice",
                "c. implementează sisteme informaționale automatizate",
                "d. nu consolidează instituțiile statului de drept"
            ],
            correct: 2
        }
    ];

    const quizContainer = document.getElementById('quiz');
    const resultBox = document.getElementById('result');

    // Generează HTML-ul pentru întrebări
    questions.forEach((q, index) => {
        const questionBlock = document.createElement('div');
        questionBlock.classList.add('question-block');
        
        let optionsHtml = '';
        q.options.forEach((opt, i) => {
            optionsHtml += `
                <label id="q${index}_opt${i}_label">
                    <input type="radio" name="q${index}" value="${i}"> 
                    <span>${opt}</span>
                </label>`;
        });

        questionBlock.innerHTML = `
            <div class="question-text">${q.q}</div>
            <div class="options">${optionsHtml}</div>
        `;
        quizContainer.appendChild(questionBlock);
    });

    function checkAnswers() {
        let score = 0;
        let allAnswered = true;

        questions.forEach((q, index) => {
            const selected = document.querySelector(`input[name="q${index}"]:checked`);
            const labels = document.querySelectorAll(`input[name="q${index}"]`);
            
            // Resetează culorile
            labels.forEach(input => {
                const label = document.getElementById(`q${index}_opt${input.value}_label`);
                label.classList.remove('correct-answer', 'wrong-answer');
            });

            if (selected) {
                const answer = parseInt(selected.value);
                const selectedLabel = document.getElementById(`q${index}_opt${answer}_label`);
                const correctLabel = document.getElementById(`q${index}_opt${q.correct}_label`);

                if (answer === q.correct) {
                    score++;
                    selectedLabel.classList.add('correct-answer');
                } else {
                    selectedLabel.classList.add('wrong-answer');
                    correctLabel.classList.add('correct-answer');
                }
            } else {
                // Dacă nu s-a răspuns, arată doar răspunsul corect
                const correctLabel = document.getElementById(`q${index}_opt${q.correct}_label`);
                correctLabel.classList.add('correct-answer');
            }
        });

        resultBox.style.display = 'block';
        resultBox.innerHTML = `Rezultat: ${score} / ${questions.length}`;
        
        // Scroll la rezultat
        resultBox.scrollIntoView({behavior: "smooth"});
    }
</script>
</body>
</html>
