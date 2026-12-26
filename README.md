# SK BRICKS ERP — Complete Starter Package

A mobile-friendly, single-page HTML/CSS/JavaScript ERP starter for SK BRICKS.

## Included modules
- Dashboard and stock overview
- Production register for 6 inch and 8 inch Fly Ash Bricks
- Additional catalogue: M-Sand, P-Sand, White P-Sand, 20mm/30mm/40mm aggregates
- Stock opening/adjustment
- Sales billing with simple GST calculation, payment and printable invoice
- Vehicle dispatch register with customer, driver, phone and vehicle details
- Customer register
- Purchases / raw-material register
- Expense register
- Basic reports and sales CSV export
- JSON backup and restore

## Run locally
Open `index.html` in a modern browser. No installation is required.

## Publish on GitHub Pages
1. Upload `index.html` and `README.md` to the root of your GitHub repository.
2. Open repository **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Wait for the Pages URL to appear.

## Important limitations
- This package stores records in the browser's localStorage on the current device/browser. GitHub Pages only hosts the files; it does not create a cloud database or synchronize data between devices.
- For real multi-user cloud ERP, authentication, permissions and database synchronization, connect a backend such as Firebase or Supabase and configure security rules.
- GST is a basic arithmetic estimate only. This is not GST-compliant accounting, tax filing, e-invoicing or e-way bill software. Confirm tax rates and compliance with your accountant.
- The dispatch register does not deduct stock a second time. Billing deducts stock; dispatch is only a transport record.
- Make regular JSON backups. Clearing browser data can erase ERP records.
- This is a functional starter ERP, not a certified accounting or statutory compliance system.

## Product catalogue
6 inch Fly Ash Bricks; 8 inch Fly Ash Bricks; M-Sand; P-Sand; White P-Sand; 20mm Aggregate; 30mm Aggregate; 40mm Aggregate.
