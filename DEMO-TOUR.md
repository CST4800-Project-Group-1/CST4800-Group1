# BuildLab — final demonstration

CST4800 Group 1

## Before presenting

Open https://cst-4800-group1.vercel.app/ and confirm that the catalog loads. Live data depends on ZenRows and retailer availability. If running locally, follow the instructions in README.md.

## Demonstration

1. Open the component catalog. Show category filters, search and price sorting.
2. Select a CPU, inspect its specifications and retailer offers, then add it to the build.
3. Select a motherboard and show the socket compatibility result. Explain that a verified socket match is not a full compatibility check.
4. Replace the motherboard or CPU with a different selection and explain a mismatch or unknown result.
5. Show the estimated total, change a component and refresh the page to demonstrate browser-local persistence.
6. Select Download PDF report. Open the report and review the selected parts, prices, socket result and source links where available.

The November 18 QA report includes examples of a verified AM5 match, an AM4/AM5 mismatch and an unverified CPU. Product availability and prices may have changed since that review.

## Offline alternative

The C++ sample catalog and TypeScript interface can be demonstrated without external provider access by following README.md. These are separate from the live website and use fictional sample products.

## Scope

BuildLab demonstrates catalog browsing, build selection, retailer comparison, socket checking and PDF export. It does not verify all PC compatibility requirements or provide a completed 3D visualization.
