# Daly-Analysis-Questions2
اسئله تحليل دالي2
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>الاختبار الشامل للتحليل الدالي - جميع النماذج</title>
    
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f4f8;
            color: #333;
            margin: 0;
            padding: 20px;
        }
        h1 { text-align: center; color: #2c3e50; margin-bottom: 5px; }
        .subtitle { text-align: center; color: #7f8c8d; margin-bottom: 30px; font-weight: bold; }
        .quiz-container { max-width: 900px; margin: 0 auto; background: white; padding: 30px; border-radius: 12px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        .section-title { background-color: #2980b9; color: white; padding: 12px; border-radius: 6px; text-align: center; margin-top: 40px; margin-bottom: 25px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .question-card { border-bottom: 1px solid #ecf0f1; padding-bottom: 25px; margin-bottom: 25px; }
        .question-card:last-child { border-bottom: none; }
        .en-text { direction: ltr; text-align: left; font-size: 1.15em; color: #2c3e50; font-weight: 600; margin-bottom: 8px; }
        .ar-text { direction: rtl; text-align: right; font-size: 1.1em; color: #34495e; margin-bottom: 15px; }
        .options { display: flex; flex-direction: column; gap: 10px; direction: ltr; }
        button { padding: 12px 15px; font-size: 1.05em; border: 2px solid #bdc3c7; background-color: #fdfdfd; color: #2c3e50; border-radius: 6px; cursor: pointer; transition: all 0.2s ease-in-out; text-align: left; }
        button:hover:not(:disabled) { background-color: #ecf0f1; border-color: #95a5a6; }
        button:disabled { cursor: not-allowed; opacity: 0.9; }
        .correct-btn { background-color: #2ecc71 !important; color: white !important; border-color: #27ae60 !important; }
        .incorrect-btn { background-color: #e74c3c !important; color: white !important; border-color: #c0392b !important; }
        .feedback { margin-top: 12px; font-weight: bold; font-size: 1.1em; text-align: center; }
        .score-container { text-align: center; margin-top: 30px; padding: 20px; background-color: #ecf0f1; border-radius: 8px; font-size: 1.5em; font-weight: bold; color: #2c3e50; position: sticky; bottom: 10px; box-shadow: 0 -2px 10px rgba(0,0,0,0.1);}
    </style>
</head>
<body>

    <div class="quiz-container">
        <h1>الاختبار الشامل للتحليل الدالي 2</h1>
        <div class="subtitle">يحتوي على 52 سؤال (من 5 نماذج امتحانية مختلفة)</div>

        <h2 class="section-title">القسم الأول: أسئلة الصح والخطأ (True / False)</h2>
        <div id="tf-container"></div>

        <h2 class="section-title">القسم الثاني: أسئلة الاختيارات (Multiple Choice)</h2>
        <div id="mcq-container"></div>

        <div class="score-container" id="scoreDisplay">
            النتيجة: 0 / 52
        </div>
    </div>

    <script>
        const tfData = [
            {en: "If M is closed sub space of a Banach space X then X/M is Banach space.", ar: "إذا كان M فضاءً جزئياً مغلقاً من فضاء بانخ X فإن فضاء القسمة X/M هو فضاء بانخ.", ans: true},
            {en: "If X is finite dimensional normed space then dim(X') > dim(X*).", ar: "إذا كان X فضاء معياري منتهي البعد فإن dim(X') > dim(X*).", ans: false},
            {en: "If X, Y are normed spaces and $T: X \\rightarrow Y$ is bounded linear function then $\\inf\\{\\mu: ||T(x)|| \\le \\mu||x|| \\forall x \\in X\\} = \\sup\\{||T(x)|| : ||x|| \\le 1\\}$.", ar: "إذا كانت T دالة خطية مقيدة فإن معيار المؤثر يحقق العلاقة المذكورة.", ans: true},
            {en: "The parallelogram law is satisfy in the space $l_p$ $\\forall p \\ge 1$.", ar: "قانون متوازي الأضلاع يتحقق في الفضاء $l_p$ لكل $p \\ge 1$.", ans: false},
            {en: "If X is inner product space then the inner function $\\langle \\cdot, \\cdot \\rangle : X \\times X \\rightarrow \\mathbb{C}$ is continuous.", ar: "إذا كان X فضاء جداء داخلي فإن دالة الجداء الداخلي مستمرة.", ans: true},
            {en: "Every orthogonal set is linearly independent.", ar: "كل مجموعة متعامدة هي مستقلة خطياً. (توضيح: خطأ لأنها يجب ألا تحوي المتجه الصفري).", ans: false},
            {en: "If M is closed subspace in $(C[a, b], || \\cdot ||_\\infty)$ then every Cauchy sequence in $C[a, b]/M$ is converge.", ar: "إذا كان M فضاءً جزئياً مغلقاً في الفضاء $C[a, b]$ فإن كل متتابعة كوشي في فضاء القسمة تتقارب.", ans: true},
            {en: "If A is any subset of a Hilbert space X then there exist a unique $a_0 \\in A$ such that $||a_0|| \\le ||a|| \\forall a \\in A$.", ar: "إذا كانت A أي مجموعة جزئية من فضاء هيلبرت X فإنه يوجد عنصر وحيد $a_0 \\in A$ يحقق أن معياره أصغر ما يمكن.", ans: false},
            {en: "The inner product function is continuous function.", ar: "دالة الجداء الداخلي هي دالة مستمرة.", ans: true},
            {en: "If $T: X \\rightarrow X$ is bounded linear function then $||T^2|| \\le ||T||^2$.", ar: "إذا كانت T دالة خطية مقيدة فإن $||T^2|| \\le ||T||^2$.", ans: true},
            {en: "If $X = M_1 \\oplus M_2$ and $\\pi: M_1 \\rightarrow X/M_2$ is define by $\\pi(x) = x + M_2$ then $Ker(\\pi) = \\{0\\}$.", ar: "في الجمع المباشر، نواة دالة الإسقاط القياسية تساوي الصفر.", ans: true},
            {en: "Let $f: X \\rightarrow F$ be linear functional. If $f$ is continuous then $Ker(f)$ is closed subspace of $X$ but the converse is not necessary true.", ar: "لتكن $f$ دالة خطية. إذا كانت مستمرة فإن النواة مغلقة ولكن العكس ليس بالضرورة صحيح.", ans: false},
            {en: "If X, Y are vector spaces, $f: X \\rightarrow Y$ is linear function and M is any convex subset of Y then $f^{-1}(M)$ is convex.", ar: "إذا كانت $f$ دالة خطية و M مجموعة محدبة في Y فإن صورتها العكسية تكون محدبة.", ans: true},
            {en: "If M is subspace of a normed space X then X/M is normed space.", ar: "إذا كان M فضاء جزئي من فضاء معياري X فإن فضاء القسمة X/M هو فضاء معياري.", ans: false},
            {en: "The dual space of $l_1$ is isomorphic with $l_\\infty$.", ar: "الفضاء المزدوج للفضاء $l_1$ متشاكل مع الفضاء $l_\\infty$.", ans: true},
            {en: "If $T \\in B(X)$ then $\\sup\\{||T(x)|| : ||x|| \\le 1\\} > \\sup\\{||T(x)|| : ||x|| = 1\\}$.", ar: "النهاية العظمى للمعيار عندما $||x|| \\le 1$ أكبر من النهاية العظمى عندما $||x|| = 1$.", ans: false},
            {en: "Let $f: X \\rightarrow Y$ be a linear function then either $f$ is continuous at every point or $f$ is not continuous at every point.", ar: "إما أن تكون الدالة الخطية f مستمرة عند كل نقطة أو غير مستمرة عند كل نقطة.", ans: true},
            {en: "If $f: X \\rightarrow F$ is linear functional and $Ker(f)$ is closed subspace of X then $f$ is Continuous.", ar: "إذا كانت نواة الدالة الخطية $Ker(f)$ فضاء جزئي مغلق، فإن f مستمرة.", ans: true},
            {en: "If M is any sub set in a vector space X then $x + M = M$ if and only if $x \\in M$.", ar: "إذا كانت M 'أي مجموعة جزئية' فإن $x + M = M$ إذا وفقط إذا كان $x \\in M$.", ans: false},
            {en: "If $X = M_1 \\oplus M_2$ where dim(X) is odd number and $M_i \\neq \\{0\\}$ then $X/M_1 \\cong X/M_2$.", ar: "إذا كان البعد لـ X عدد فردي، فإن فضاءي القسمة متشاكلان.", ans: false},
            {en: "If X,Y are normed spaces and $f:X \\rightarrow Y$ is any function then $f$ is continuous at 0 if and only if $f$ is continuous at every point $x \\in X$.", ar: "إذا كانت f 'أي دالة' فهي مستمرة عند 0 إذا وفقط إذا كانت مستمرة عند كل نقطة.", ans: false},
            {en: "If Y is bounded subset of a normed space X then $(\\frac{1}{n}x_n) \\rightarrow 0$ for arbitrary sequence $\\{x_n\\}$ in Y.", ar: "إذا كانت Y مجموعة مقيدة، فإن المتتابعة المضروبة بـ 1/n تتقارب للصفر.", ans: true},
            {en: "If X is normed space and $T \\in B(X)$ then $||T^n|| \\le ||T||^n$ for every positive integer n.", ar: "معيار تركيب المؤثر المقيد $||T^n|| \\le ||T||^n$.", ans: true},
            {en: "The space $l_1^*$ is separable space.", ar: "الفضاء المزدوج للفضاء $l_1$ هو فضاء قابل للفصل.", ans: false},
            {en: "If X is inner product space and $\\{x_n\\} \\rightarrow x$ in the space X then $\\{||x_n||\\} \\rightarrow ||x||$.", ar: "تقارب المتتابعة $x_n \\rightarrow x$ يؤدي إلى تقارب المعايير.", ans: true},
            {en: "If X, Y are finite dimension vector spaces then $dim(L(X, Y)) = dim(X) + dim(Y)$.", ar: "بُعد فضاء التحويلات الخطية يساوي حاصل جمع البعدين.", ans: false},
            {en: "If M is subspace of a vector space X and $\\pi: X \\rightarrow X/M$ is define by $\\pi(x) = x + M$ then $\\pi$ is one-to-one.", ar: "دالة الإسقاط القياسية $\\pi$ هي دالة متباينة.", ans: false},
            {en: "If V is finite dimension vector space and M is subspace of V then $dim(V) = dim(M)dim(V/M)$.", ar: "العلاقة بين الأبعاد هي: $dim(V) = dim(M) \\times dim(V/M)$.", ans: false},
            {en: "If X is normed space and Y is Banach space then $B(X, Y)$ is Banach space.", ar: "إذا كان Y فضاء بانخ، فإن فضاء المؤثرات الخطية المقيدة B(X, Y) هو فضاء بانخ.", ans: true},
            {en: "The space X is inner product space if and only if the parallelogram law is satisfy.", ar: "الفضاء X هو فضاء جداء داخلي إذا وفقط إذا تحقق قانون متوازي الأضلاع.", ans: true}
        ];

        const mcqData = [
            {en: "If X,Y are vector spaces and $f:X \\rightarrow Y$ is bounded linear function then $f^{-1}\\{0\\}$ is...", ar: "الصورة العكسية للصفر تحت تأثير مؤثر خطي مقيد هي:", opts: ["(a) Closed subspace of X", "(b) subspace of X but not necessary closed", "(c) no one of them"], ans: 0},
            {en: "Let $f: R^n \\rightarrow R^n$ be a linear function. ...", ar: "إذا كانت f دالة خطية من $R^n$ إلى $R^n$ فإن:", opts: ["(a) If f is one to one then f is onto but the convers is not necessary true", "(b) If f is onto then f is one to one but the convers is not necessary true", "(c) f is one to one if and only if f is onto"], ans: 2},
            {en: "If $\\{x_n\\}$ is Cauchy sequence in an inner product space X then $\\{||x_n||\\}$ is ...", ar: "إذا كانت $\\{x_n\\}$ متتابعة كوشي، فإن متتابعة المعايير $\\{||x_n||\\}$ تكون:", opts: ["(a) Cauchy not converge", "(b) converge", "(c) no one of them"], ans: 1},
            {en: "The space $(C[-1, 1], || \\cdot ||_2)$ is ...", ar: "الفضاء $(C[-1, 1], || \\cdot ||_2)$ هو فضاء:", opts: ["(a) Inner product but not complete", "(b) Hilbert", "(c) Banach not Hilbert"], ans: 0},
            {en: "If A is subset of an inner product space then ...", ar: "إذا كانت A مجموعة جزئية من فضاء جداء داخلي فإن العلاقة مع متعامدها المزدوج:", opts: ["(a) $A = A^{\\perp \\perp}$", "(b) $A \\subseteq A^{\\perp \\perp}$", "(c) $A^{\\perp \\perp} \\subseteq A$"], ans: 1},
            {en: "-------- theorem say's if X is inner product space and $\\{x_i\\}$ are linearly independent then there exist orthogonal vectors $\\{y_i\\}$ such that $span\\{x_i\\} = span\\{y_i\\}$.", ar: "المبرهنة التي تحول مجموعة مستقلة خطياً إلى مجموعة متعامدة هي:", opts: ["(a) Cauchy", "(b) Bessel's inequality", "(c) Gram Schmidt"], ans: 2},
            {en: "In the normed space X:", ar: "في الفضاء المعياري X:", opts: ["(a) If $x_n \\rightarrow x$ then $||x_n|| \\rightarrow ||x||$ but the converse is not true", "(b) If $||x_n|| \\rightarrow ||x||$ then $x_n \\rightarrow x$ but the converse is not true", "(c) $x_n \\rightarrow x$ if and only if $||x_n|| \\rightarrow ||x||$"], ans: 0},
            {en: "Let X be a complex normed space.", ar: "ليكن X فضاء معياري عقدي.", opts: ["(a) If parallelogram law satisfy then X is inner product, the convers is not true", "(b) If X is inner product space then the parallelogram law is satisfy, the convers is not true", "(c) X is inner product space if and only if the parallelogram law is satisfy"], ans: 2},
            {en: "The space $(l_2, || \\cdot ||_2)$ is --------- space.", ar: "الفضاء $(l_2, || \\cdot ||_2)$ هو فضاء:", opts: ["(a) Banach not Hilbert", "(b) Hilbert", "(c) not complete"], ans: 1},
            {en: "Let X,Y are normed spaces and $T: X \\rightarrow Y$ is bounded linear. If D is the set of continuous points for T, ... then", ar: "إذا كانت T مؤثر خطي مقيد، و D هي مجموعة النقاط التي تكون عندها T مستمرة، فإن:", opts: ["(a) $D = \\emptyset$", "(b) D is non empty proper subset of X", "(c) D = X"], ans: 2},
            {en: "If $f:X \\rightarrow Y$ is linear function and --------- then $f$ is one-to-one if and only if $f$ is onto.", ar: "الدالة الخطية f تكون متباينة إذا وفقط إذا كانت شاملة عندما يكون:", opts: ["(a) $dim(X) = dim(Y)$", "(b) $dim(X) = dim(Y) < \\infty$", "(c) $dim(X) < dim(Y)$"], ans: 1},
            {en: "If M is subspace of a vector space X and $\\pi: X \\rightarrow X/M$ is define by $\\pi(x) = x + M$ then $\\pi$ is ...", ar: "دالة الإسقاط $\\pi(x) = x + M$ تكون:", opts: ["(a) linear, one-to-one and onto", "(b) linear, one-to-one, not onto", "(c) linear, onto, not one-to-one"], ans: 2},
            {en: "If X is normed space and --------- then B(X,Y) is Banach space.", ar: "الفضاء B(X,Y) هو فضاء بانخ عندما يكون:", opts: ["(a) Y is normed space", "(b) Y is Banach space", "(c) X is complete"], ans: 1},
            {en: "The dual space of $l_2$ is isomorphic with ...", ar: "الفضاء المزدوج للفضاء $l_2$ متشاكل مع:", opts: ["(a) $l_2$", "(b) $l_1$", "(c) $l_\\infty$"], ans: 0},
            {en: "The space $(C[a, b], || \\cdot ||_\\infty)$ is --------- space.", ar: "الفضاء $(C[a, b], || \\cdot ||_\\infty)$ هو:", opts: ["(a) Hilbert", "(b) Banach not Hilbert", "(c) not Banach"], ans: 1},
            {en: "The space $l_p$ is Hilbert space when ...", ar: "الفضاء $l_p$ هو فضاء هيلبرت عندما يكون:", opts: ["(a) $p \\ge 1$", "(b) $p = \\infty$", "(c) $p = 2$"], ans: 2},
            {en: "If $X = M_1 \\oplus M_2$ and $\\pi: M_1 \\rightarrow X/M_2$ is define by $\\pi(x) = x + M_2$ then $Ker(\\pi) = \\dots$", ar: "في الجمع المباشر، نواة دالة الإسقاط تساوي:", opts: ["(a) $M_1$", "(b) $M_2$", "(c) $\\{0\\}$"], ans: 2},
            {en: "Let M be a proper sub space of X such that dim(X)=n, dim(M)>n/2 then dim(X/M) ... n/2.", ar: "إذا كان بعد M أكبر من نصف بعد X، فإن بعد فضاء القسمة علاقته بالنصف هي:", opts: ["(a) $<$", "(b) $>$", "(c) $=$"], ans: 0},
            {en: "If X= ------ then X* is isomorphic with X.", ar: "أي من الفضاءات التالية فضاءه المزدوج متشاكل معه:", opts: ["(a) $l_1$", "(b) $l_2$", "(c) $C[a,b]$"], ans: 1},
            {en: "If $\\{x_n\\}$ is Cauchy sequence in an inner product space X and $y \\in X$ then $\\{\\langle x_n, y \\rangle\\}$ is ...", ar: "متتابعة الجداء الداخلي $\\langle x_n, y \\rangle$ تكون:", opts: ["(a) Cauchy not converge", "(b) converge", "(c) not converge"], ans: 1},
            {en: "If p= ------ then $l_p$ is Hilbert space.", ar: "الفضاء $l_p$ هو فضاء هيلبرت إذا كان p يساوي:", opts: ["(a) $\\infty$", "(b) 1", "(c) 2"], ans: 2},
            {en: "If $Y = \\{x=(x_i) \\in l_2 : x_{2i} = 0, i=1,2,...\\}$ then Y is ... of $l_2$.", ar: "المجموعة التي عناصرها الزوجية صفر في فضاء $l_2$ تمثل:", opts: ["(a) closed sub space", "(b) sub space not necessary closed", "(c) sub set not necessary sub space"], ans: 0}
        ];

        let tfHtml = '';
        tfData.forEach((q, i) => {
            tfHtml += `
            <div class="question-card">
                <div class="en-text">${i + 1}. ${q.en}</div>
                <div class="ar-text">${q.ar}</div>
                <div class="options">
                    <button onclick="checkAnswer(this, ${q.ans === true})">True (صح)</button>
                    <button onclick="checkAnswer(this, ${q.ans === false})">False (خطأ)</button>
                </div>
                <div class="feedback"></div>
            </div>`;
        });
        document.getElementById('tf-container').innerHTML = tfHtml;

        let mcqHtml = '';
        mcqData.forEach((q, i) => {
            let optsHtml = '';
            q.opts.forEach((opt, optIndex) => {
                optsHtml += `<button onclick="checkAnswer(this, ${optIndex === q.ans})">${opt}</button>`;
            });
            mcqHtml += `
            <div class="question-card">
                <div class="en-text">${i + 31}. ${q.en}</div>
                <div class="ar-text">${q.ar}</div>
                <div class="options">${optsHtml}</div>
                <div class="feedback"></div>
            </div>`;
        });
        document.getElementById('mcq-container').innerHTML = mcqHtml;

        let correctCount = 0;
        let totalAnswered = 0;

        function checkAnswer(button, isCorrect) {
            let optionsContainer = button.parentElement;
            let feedbackDiv = optionsContainer.nextElementSibling;
            let allButtons = optionsContainer.querySelectorAll('button');

            allButtons.forEach(btn => {
                btn.disabled = true;
                if (btn.getAttribute('onclick').includes('true')) {
                    btn.style.border = "2px solid #2ecc71";
                    btn.style.color = "#27ae60";
                    btn.style.fontWeight = "bold";
                }
            });

            totalAnswered++;
            if (isCorrect) {
                button.classList.add('correct-btn');
                feedbackDiv.innerHTML = "<span style='color: #27ae60;'>✅ إجابة صحيحة! Correct!</span>";
                correctCount++;
            } else {
                button.classList.add('incorrect-btn');
                feedbackDiv.innerHTML = "<span style='color: #c0392b;'>❌ إجابة خاطئة! Incorrect!</span>";
            }

            document.getElementById('scoreDisplay').innerText = `النتيجة: ${correctCount} / 52 (أجبت على ${totalAnswered})`;
        }
    </script>

    <script>
        MathJax = {
          tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] }
        };
    </script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

</body>
</html>
