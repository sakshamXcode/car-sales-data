<img src=".github/banner.webp" alt="Car sales data: a chart you can click" width="100%">

# Car sales data

**A chart that works as a filter.** Click a company in the pie and the table below shows only its models. "Show all" brings everything back.

It is a small, complete example of a chart and a table that share one state, the thing most dashboards need first.

## How it works

Chart and table share one state.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Car sales data works: Sales numbers, then The pie, then Click a slice, then Chosen company, then The table"></picture></a>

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
