<img src=".github/banner.webp" alt="Car sales data: a chart you can click" width="100%">

# Car sales data

**A chart that works as a filter.** Click a company in the pie and the table below shows only its models. "Show all" brings everything back.

It is a small, complete example of a chart and a table that share one state, the thing most dashboards need first.

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Car sales data. What: A pie of car sales and a table next to each other. Click a company, and the table shows its models. Why: A table hides the big picture, a chart hides the details. Together they answer a question. How: 1. See the whole market. Every slice is one company, every number comes from one small file. 2. Click a slice. The chart tells the page which company you picked. 3. Read the models behind it. The table now shows only that company. Chart and table share one state."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Somebody with a table nobody reads who wants to show it in one look. A React developer who wants a chart to control something else. A sales team that wants to put in its own numbers: one small file."></picture>

## How it works

Chart and table share one state.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Car sales data works: Sales numbers, then The pie, then Click a slice, then Chosen company, then The table. One example, Click on one company: 1. A list: company, model, how many were sold. 2. Ford: 120 of one model and 70 of another make a slice of 190. 3. You click on Ford. 4. The page remembers one word: Ford. 5. The table shows two lines: F-150 and Mustang."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Sales numbers.** One small file, put in your own. <sub>data</sub> [`data.js`](src/data.js)
2. **The pie.** Chart.js. <sub>screen</sub> [`SalesPieChart.js`](src/SalesPieChart.js)
3. **Click a slice.** <sub>you</sub> [`SalesPieChart.js`](src/SalesPieChart.js)
4. **Chosen company.** One useState in App.js. <sub>State</sub> [`App.js`](src/App.js)
5. **The table.** Only the models of that company. <sub>screen</sub> [`SalesTable.js`](src/SalesTable.js) → step 2 (show all)

</details>

## Built with

React and Chart.js. The sales numbers are sample data in [`src/data.js`](src/data.js), so you can swap in your own.

## Run it

```bash
git clone https://github.com/sakshamXcode/car-sales-data.git
cd car-sales-data
npm install
npm start
```

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
