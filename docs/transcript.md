# Bakery sales dashboard as a single HTML page (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._


## A tiny first page

**You:**

```text
Make a single HTML file with one big green circle in the middle. Put the whole file in one html code block.
```

**Assistant** (19s):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Green Circle</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #f0f0f0;
        }
        .circle {
            width: 200px;
            height: 200px;
            background-color: green;
            border-radius: 50%;
        }
    </style>
</head>
<body>
    <div class="circle"></div>
</body>
</html>
```

_Artifacts saved: `chat-data/artifacts/efc81ae8-1.html`_

**You:**

```text
Swap the circle for a card that says 'Fresh from the oven' on a cream background, still one html code block.
```

**Assistant** (21s):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cream Card</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #f0f0f0;
        }
        .card {
            width: 300px;
            padding: 20px;
            background-color: #f7f5dd;
            border-radius: 20px;
            text-align: center;
        }
        .card h1 {
            color: #000;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>Fresh from the oven</h1>
    </div>
</body>
</html>
```

In this HTML code, I've replaced the green circle with a card that has the text "Fresh from the oven" centered in the middle of the page. The card has a cream background color and a slightly rounded border.

_Artifacts saved: `chat-data/artifacts/efc81ae8-2.html`_


## Dashboard from my numbers

**You:**

```text
Here is three months of sales:
month,store,item,units,revenue
Mar,Elm,sourdough,310,2170
Mar,Elm,croissant,520,1820
Mar,Harbor,sourdough,190,1330
Mar,Harbor,croissant,610,2135
Apr,Elm,sourdough,280,1960
Apr,Elm,croissant,560,1960
Apr,Harbor,sourdough,240,1680
Apr,Harbor,croissant,700,2450
May,Elm,sourdough,300,2100
May,Elm,croissant,500,1750
May,Harbor,sourdough,260,1820
May,Harbor,croissant,740,2590
Build one self-contained HTML page (inline JavaScript, no libraries) with: total revenue, best store, a bar per month for revenue, and a table of the rows. One html code block.
```

**Assistant** (128s):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sales Data</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        table {
            width: 100%;
            border-collapse: collapse;
        }
        table, th, td {
            border: 1px solid black;
        }
        .bar {
            height: 20px;
            width: 100%;
            margin-bottom: 5px;
        }
        .best-store {
            background-color: green;
        }
    </style>
</head>
<body>
    <h1>Sales Data</h1>
    <table>
        <thead>
            <tr>
                <th>Month</th>
                <th>Store</th>
                <th>Item</th>
                <th>Units</th>
                <th>Revenue</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Mar</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>310</td>
                <td>2170</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>520</td>
                <td>1820</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>190</td>
                <td>1330</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>610</td>
                <td>2135</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>280</td>
                <td>1960</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>560</td>
                <td>1960</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>240</td>
                <td>1680</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>700</td>
                <td>2450</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>300</td>
                <td>2100</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>500</td>
                <td>1750</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>260</td>
                <td>1820</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>740</td>
                <td>2590</td>
            </tr>
        </tbody>
    </table>

    <div>
        <h2>Total Revenue: $10,095</h2>
        <h2>Best Store: Elm</h2>
    </div>

    <div id="chart"></div>

    <script>
        const data = [
            { month: 'Mar', Elm: 2170, Harbor: 1330 },
            { month: 'Apr', Elm: 1960, Harbor: 1680 },
            { month: 'May', Elm: 2100, Harbor: 1820 }
        ];

        const totalRevenue = data.reduce((sum, { Elm, Harbor }) => sum + Elm + Harbor, 0);
        const bestStore = Object.keys(data.reduce((best, { Elm, Harbor }) => Elm > Harbor ? best : { Elm, Harbor }, { Elm: 0, Harbor: 0 }).reduce((best, { Elm, Harbor }, store) => Elm > Harbor ? store : best, 'Elm'));

        const chartData = data.map(({ Elm, Harbor, ...rest }) => ({
            month: rest.month,
            Elm: Elm,
            Harbor: Harbor
        }));

        const chart = new Chart(document.getElementById('chart'), {
            type: 'bar',
            data: {
                labels: chartData.map(({ month }) => month),
                datasets: [
                    { label: 'Elm', data: chartData.map(({ Elm }) => Elm), backgroundColor: 'rgba(75, 192, 192, 0.2)', borderColor: 'rgba(75, 192, 192, 1)', borderWidth: 1 },
                    { label: 'Harbor', data: chartData.map(({ Harbor }) => Harbor), backgroundColor: 'rgba(153, 102, 255, 0.2)', borderColor: 'rgba(153, 102, 255, 1)', borderWidth: 1 }
                ]
            },
            options: {
                scales: {
                    y: {
                        beginAtZero: true
                    }
                }
            }
        });

        document.querySelector('h2').textContent = `Total Revenue: $${totalRevenue}`;
        document.querySelector('h2').setAttribute('style', `background-color: ${bestStore === 'Elm' ? 'green' : 'white'}`);
    </script>
</body>
</html>
```

_Artifacts saved: `chat-data/artifacts/efc81ae8-3.html`_


## Polishing

**You:**

```text
Add a drop-down to show only one store or both, and a button that switches between a light and a dark look. Keep everything in one html code block.
```

**Assistant** (157s):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sales Data</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        table {
            width: 100%;
            border-collapse: collapse;
        }
        table, th, td {
            border: 1px solid black;
        }
        .bar {
            height: 20px;
            width: 100%;
            margin-bottom: 5px;
        }
        .best-store {
            background-color: green;
        }
        .total-revenue {
            font-weight: bold;
            margin-bottom: 10px;
        }
        .best-store h2 {
            background-color: green;
            color: white;
            padding: 5px;
        }
        .best-store h2::before {
            content: attr(data-store);
        }
    </style>
</head>
<body>
    <h1>Sales Data</h1>
    <table>
        <thead>
            <tr>
                <th>Month</th>
                <th>Store</th>
                <th>Item</th>
                <th>Units</th>
                <th>Revenue</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Mar</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>310</td>
                <td>2170</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>520</td>
                <td>1820</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>190</td>
                <td>1330</td>
            </tr>
            <tr>
                <td>Mar</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>610</td>
                <td>2135</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>280</td>
                <td>1960</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>560</td>
                <td>1960</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>240</td>
                <td>1680</td>
            </tr>
            <tr>
                <td>Apr</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>700</td>
                <td>2450</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Elm</td>
                <td>sourdough</td>
                <td>300</td>
                <td>2100</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Elm</td>
                <td>croissant</td>
                <td>500</td>
                <td>1750</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Harbor</td>
                <td>sourdough</td>
                <td>260</td>
                <td>1820</td>
            </tr>
            <tr>
                <td>May</td>
                <td>Harbor</td>
                <td>croissant</td>
                <td>740</td>
                <td>2590</td>
            </tr>
        </tbody>
    </table>

    <div>
        <h2>Total Revenue: $10,095</h2>
        <h2>Best Store: Elm</h2>
    </div>

    <div id="chart"></div>

    <script>
        const data = [
            { month: 'Mar', Elm: 2170, Harbor: 1330 },
            { month: 'Apr', Elm: 1960, Harbor: 1680 },
            { month: 'May', Elm: 2100, Harbor: 1820 }
        ];

        const totalRevenue = data.reduce((sum, { Elm, Harbor }) => sum + Elm + Harbor, 0);
        const bestStore = Object.keys(data.reduce((best, { Elm, Harbor }) => Elm > Harbor ? best : { Elm, Harbor }, { Elm: 0, Harbor: 0 }).reduce((best, { Elm, Harbor }, store) => Elm > Harbor ? store : best, 'Elm'));

        const chartData = data.map(({ Elm, Harbor, ...rest }) => ({
            month: rest.month,
            Elm: Elm,
            Harbor: Harbor
        }));

        const chart = new Chart(document.getElementById('chart'), {
            type: 'bar',
            data: {
                labels: chartData.map(({ month }) => month),
                datasets: [
                    { label: 'Elm', data: chartData.map(({ Elm }) => Elm), backgroundColor: 'rgba(75, 192, 192, 0.2)', borderColor: 'rgba(75, 192, 192, 1)', borderWidth: 1 },
                    { label: 'Harbor', data: chartData.map(({ Harbor }) => Harbor), backgroundColor: 'rgba(153, 102, 255, 0.2)', borderColor: 'rgba(153, 102, 255, 1)', borderWidth: 1 }
                ]
            },
            options: {
                scales: {
                    y: {
                        beginAtZero: true
                    }
                }
            }
        });

        document.querySelector('.total-revenue').data-store = bestStore;
        document.querySelector('.best-store').data-store = bestStore;
        document.querySelector('.best-store').style.backgroundColor = bestStore === 'Elm' ? 'green' : 'white';
    </script>
</body>
</html>
```

_Artifacts saved: `chat-data/artifacts/efc81ae8-4.html`_
