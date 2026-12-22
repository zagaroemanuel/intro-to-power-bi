# Clean Shores Great Lakes - Power BI practice case

## Background

Litter on the shores of Africa's Great Lakes ends up in the water, in fishing nets and in the fish that lakeside communities eat. In 2023 the Clean Shores, Great Lakes project ran 69 volunteer cleanups along the Tanzanian shores of Lake Victoria (48 sites), Lake Nyasa (12 sites) and Lake Tanganyika (9 sites). The first campaign ran from February to April 2023 (35 sites) and the second from August to September 2023 (34 sites). In total, 5,483 volunteers collected 431,328 items weighing 25,981 kg. At each site they counted and weighed the litter by type, and they recorded every brand they could identify.

The project team has limited resources for its next litter prevention campaign. It needs to know where to act, which kinds of litter to target and which companies to approach about their packaging.

The two files are the supplementary tables (Table S1) of the papers below, in their original layout: title rows, merged headers, totals rows, extra spaces and coordinates in mixed formats. Clean them in Power Query before you build the report.

## The papers

- Waste audit: Mayoma, B.S., Yusuph, M.A., Sailas, H., Emanuel, Z., et al. (2025). Abundance and characteristics of anthropogenic litter along the Tanzanian shores of the African Great Lakes: including volunteer involvement, outreach, and stakeholder engagement in a holistic approach. Environmental Science and Pollution Research, 32, 14127-14141. https://doi.org/10.1007/s11356-025-36528-8
- Brand audit: Khan, F.R., Yusuph, M.A., Sørensen, C., & Mayoma, B.S. (2026). Brand audit attribution of plastic litter in the African Great Lakes: dominance of national manufacturers and implications for extended producer responsibility. Environmental Science and Pollution Research, 33, 11654-11664. https://doi.org/10.1007/s11356-026-38019-w

## The data

| File | What it holds | Rows |
|---|---|---|
| Waste_Audit.csv | One row per cleanup: site, coordinates, date, campaign, district, lake, shore type, main activities nearby, area cleaned, time spent, volunteers, total weight and items, items per square metre, items per person per hour, and item counts by type | 69 sites |
| Brand_Audit.csv | One row per brand and item type: waste category, item category, brand, manufacturer, origin (national, regional or international) and count | 346 rows |

The brand audit is pooled across the whole study and has no site column, so brand analysis stays at study level.

The waste audit holds all 87 item columns, in 12 materials from plastics to electrical waste. A few small changes make it easier to work with: five repeated column names now include their material (Paper bags, Other sanitary, Other medical, Other paper and Other pottery/ceramics), the item category row names the material for every group after plastics, and the last two columns were left out because one is empty and the other repeats Total items.

## The business problem

Use the two files to help the project team plan its next campaign.

1. Items: how many litter items were collected, in total, by campaign, by lake and by site? Compare sites by total items, by items per square metre and by items per person per hour, and see how the top 10 sites change when you switch measures.
2. Types: group the items by category and type. Which types dominate overall, and which dominate at your priority sites?
3. Hotspots: put the sites on a map and identify the hotspots of plastic litter. Clean the coordinates first, because they come in several formats.
4. Brands: rank manufacturers by the number of identifiable plastic items, and work out the share of branded plastic that the top three manufacturers account for. Compare national, regional and international manufacturers, and check whether some manufacturer names are spelled in more than one way.
5. Behaviour and consumption: what do the leading items say about how people buy, use and throw away products near the lakes? Look at single-use drinks bottles, bags, food wrappers, sachets and cigarette litter, and compare sites by their main activity, such as fish landing sites, markets, transport points and settlements.
6. The papers: compare your results with the papers. The waste audit paper's Figure 4 shows items per site, items per square metre and items per person per hour, and its Table 2 lists the top 10 sites by the last two measures. Then look for other findings in the papers that your report can test or challenge.

Check figures:

- 69 sites and 431,328 litter items.
- Plastic beverage bottles 89,766 items (20.8%) and plastic bags 85,605 items (19.8%).
- Highest items per square metre: Kamanga Garden, at 13.9.
- Branded items 11,207, of which 9,951 are plastic.
- Top three manufacturers: 52.9% of branded plastic items.

Deliverable: a short recommendation for the project team. Pick three sites for follow-up and explain the measure you used to choose them, then propose one action on a leading litter type and one action with a manufacturer. Each point should refer to a visual in your report.

## Loading the data

Raw links:

- Waste audit: https://raw.githubusercontent.com/zagaroemanuel/intro-to-power-bi/refs/heads/main/clean-shores-great-lakes/Waste_Audit.csv
- Brand audit: https://raw.githubusercontent.com/zagaroemanuel/intro-to-power-bi/refs/heads/main/clean-shores-great-lakes/Brand_Audit.csv

### Power BI Desktop (Windows)

1. Choose Get data, then Web.
2. Paste a raw link and choose OK. If you are asked how to sign in, choose Anonymous.
3. In the preview, choose Transform Data to open Power Query and start cleaning.
4. Repeat for the second file.

You can also download a file from GitHub and choose Get data, then Text/CSV.

### Power BI service (browser, works on a Mac)

1. Open a workspace and choose New item.
2. Choose Semantic model or Dataflow Gen2, depending on what your workspace offers, and then Get data.
3. Choose Text/CSV or Web, paste a raw link, and set the authentication to Anonymous.
4. Clean the table in Power Query Online, then repeat for the second file.

Because the raw links point to files on GitHub, the report picks up any update to a file at the same link when it refreshes.
