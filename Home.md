<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Калькулятор площади треугольника</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .calculator {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        .input-group {
            margin-bottom: 10px;
        }
        .input-group label {
            display: block;
            margin-bottom: 5px;
        }
        .input-group input {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        .button {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            background-color: #4CAF50;
            color: #fff;
            cursor: pointer;
        }
        .button:hover {
            background-color: #3e8e41;
        }
        .result {
            margin-top: 20px;
            font-size: 18px;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <h2>Калькулятор площади треугольника</h2>
        <form id="triangle-form">
            <div class="input-group">
                <label for="a">Сторона a:</label>
                <input type="number" id="a" required>
            </div>
            <div class="input-group">
                <label for="b">Сторона b:</label>
                <input type="number" id="b" required>
            </div>
            <div class="input-group">
                <label for="c">Сторона c:</label>
                <input type="number" id="c" required>
            </div>
            <button class="button" type="submit">Рассчитать</button>
        </form>
        <div class="result" id="result"></div>
    </div>

    <script>
        const form = document.getElementById('triangle-form');
        const resultElement = document.getElementById('result');

        form.addEventListener('submit', (e) => {
            e.preventDefault();

            const a = parseFloat(document.getElementById('a').value);
            const b = parseFloat(document.getElementById('b').value);
            const c = parseFloat(document.getElementById('c').value);

            if (a <= 0 ||  b <= 0 || c <= 0) {
                resultElement.textContent = 'Стороны треугольника должны быть положительными числами.';
                return;
            }

            if (a + b <= c || a + c <= b || b + c <= a) {
                resultElement.textContent = 'Такой треугольник не существует.';
                return;
            }

            const p = (a + b + c) / 2;
            const s = Math.sqrt(p * (p - a) * (p - b) * (p - c));

            resultElement.textContent = `Площадь треугольника: ${s.toFixed(2)} квадратных единиц`;
        });
    </script>
</body>
</html>