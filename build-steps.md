# Build steps (Power BI Desktop)

1. **Get Data > Text/CSV**: load the 3 files in `data/`. Click **Transform Data** to open Power Query.
2. **Power Query**: check column types (Date = Date, Amount = Whole number). Remove blank rows if any. Click **Close & Apply**.
3. **Model view**: link `fact_sales[ProductID]` to `dim_product[ProductID]` and `fact_sales[RegionID]` to `dim_region[RegionID]` (many-to-one, single direction). This is a star schema.
4. **New measure**: add each line from `dax-measures.txt`.
5. **Report view**: add
   - 3 Cards: Total Sales, Total Orders, Average Order
   - Bar chart: Product (axis) and Total Sales (values)
   - Line chart: Date (month) and Total Sales
   - Slicer: dim_region[Region]
6. Test the slicer, then take screenshots (Windows: Win + Shift + S): Power Query, Model view, final report, slicer applied.
7. Optional: **File > Publish** to Power BI Service (needs a work/school account).
