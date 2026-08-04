[fits.html](https://github.com/user-attachments/files/30701495/fits.html)
# dora-chan
Taglines &amp; Catchphrases"Fit for the Journey. Styled for Strength.""Wear Your Passion.""Precision Apparel for the Modern Lifestyle.""
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Client Requirement Worksheet - vanshfits</title>
    <style>
        :root {
            --primary-color: #2563eb;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --border-color: #e2e8f0;
            --text-color: #0f172a;
            --text-muted: #64748b;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.5;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }

        h1 {
            margin: 0 0 10px 0;
            color: var(--primary-color);
        }

        .subtitle {
            color: var(--text-muted);
            font-size: 1.1rem;
            margin: 0;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border: 1px solid var(--border-color);
        }

        .step-tag {
            display: inline-block;
            background-color: #dbeafe;
            color: var(--primary-color);
            font-weight: bold;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            margin-bottom: 10px;
        }

        h2 {
            margin-top: 0;
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 0.95rem;
        }

        .hint {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        input[type="text"],
        input[type="number"],
        textarea,
        select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 0.95rem;
        }

        textarea {
            resize: vertical;
            height: 80px;
        }

        /* Table Styling */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
            margin-bottom: 15px;
        }

        th, td {
            border: 1px solid var(--border-color);
            padding: 10px;
            text-align: left;
        }

        th {
            background-color: #f1f5f9;
            font-size: 0.9rem;
        }

        .checkbox-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 10px;
        }

        .checkbox-label {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: normal;
            cursor: pointer;
        }

        .checkbox-label input {
            width: auto;
        }

        /* Prompt Output Box */
        .prompt-box {
            background: #1e293b;
            color: #f8fafc;
            padding: 20px;
            border-radius: 8px;
            font-family: monospace;
            white-space: pre-wrap;
            word-wrap: break-word;
            margin-top: 15px;
            line-height: 1.6;
        }

        .actions {
            display: flex;
            gap: 10px;
            justify-content: flex-end;
            margin-top: 20px;
        }

        button {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s;
        }

        button:hover {
            background-color: #1d4ed8;
        }

        .btn-secondary {
            background-color: #64748b;
        }

        .btn-secondary:hover {
            background-color: #475569;
        }

        @media print {
            .no-print {
                display: none;
            }
            body {
                background-color: white;
                padding: 0;
            }
            .card {
                box-shadow: none;
                border: 1px solid #ccc;
                page-break-inside: avoid;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Booking Website Client Worksheet</h1>
        <p class="subtitle">Single-Page Booking Website Requirement Gathering Framework</p>
        <div class="actions no-print">
            <button onclick="window.print()" class="btn-secondary">Print / Save as PDF</button>
        </div>
    </header>

    <form id="clientForm">
        <div class="card">
            <span class="step-tag">STEP 01</span>
            <h2>Business & Customer Profile</h2>
            
            <div class="form-group">
                <label for="bizName">Business Name</label>
                <input type="text" id="bizName" value="vanshfits">
            </div>

            <div class="form-group">
                <label for="bizType">Type of Business</label>
                <input type="text" id="bizType" value="Clothing & Fashion Brand / Custom Styling">
            </div>

            <div class="form-group">
                <label for="staffNames">Owner / Stylist / Staff Names</label>
                <div class="hint">Shown on site for trust</div>
                <input type="text" id="staffNames" value="Founded and styled by Vansh">
            </div>

            <div class="form-group">
                <label for="idealCustomer">Who is the Ideal Customer?</label>
                <input type="text" id="idealCustomer" value="Fashion-conscious youth and young adults looking for modern, high-quality fits">
            </div>

            <div class="form-group">
                <label for="currentBookingMethod">Current Booking Method</label>
                <input type="text" id="currentBookingMethod" value="Instagram DMs & WhatsApp messages">
            </div>

            <div class="form-group">
                <label for="biggestProblem">Biggest Scheduling Problem Today</label>
                <input type="text" id="biggestProblem" value="Lost DM requests, delayed styling responses, double-booking consultation slots">
            </div>
        </div>

        <div class="card">
            <span class="step-tag">STEP 02</span>
            <h2>Service Menu & Pricing</h2>
            <p class="hint">List every bookable service below.</p>

            <table id="servicesTable">
                <thead>
                    <tr>
                        <th>Service Name</th>
                        <th>Duration (mins)</th>
                        <th>Price (₹)</th>
                        <th>Deposit Required?</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><input type="text" class="srv-name" value="Custom Fit Fitting & Consultation"></td>
                        <td><input type="number" class="srv-time" value="30"></td>
                        <td><input type="number" class="srv-price" value="499"></td>
                        <td>
                            <select class="srv-deposit">
                                <option value="No">No</option>
                                <option value="Yes" selected>Yes</option>
                            </select>
                        </td>
                    </tr>
                    <tr>
                        <td><input type="text" class="srv-name" value="Personal Styling Session"></td>
                        <td><input type="number" class="srv-time" value="60"></td>
                        <td><input type="number" class="srv-price" value="1299"></td>
                        <td>
                            <select class="srv-deposit">
                                <option value="No">No</option>
                                <option value="Yes" selected>Yes</option>
                            </select>
                        </td>
                    </tr>
                    <tr>
                        <td><input type="text" class="srv-name" value="Wardrobe Makeover Session"></td>
                        <td><input type="number" class="srv-time" value="90"></td>
                        <td><input type="number" class="srv-price" value="2499"></td>
                        <td>
                            <select class="srv-deposit">
                                <option value="No">No</option>
                                <option value="Yes" selected>Yes</option>
                            </select>
                        </td>
                    </tr>
                </tbody>
            </table>
            <button type="button" onclick="addServiceRow()" class="btn-secondary no-print">+ Add Row</button>

            <br><br>
            <div class="form-group">
                <label>Payment Methods to Support</label>
                <div class="checkbox-group">
                    <label class="checkbox-label"><input type="checkbox" id="payCard" value="Card payment (Stripe)"> Card payment (Stripe)</label>
                    <label class="checkbox-label"><input type="checkbox" id="payUpi" value="UPI / Local Wallet" checked> UPI / Local Wallet</label>
                    <label class="checkbox-label"><input type="checkbox" id="payVenue" value="Pay at venue"> Pay at venue (no online charge)</label>
                    <label class="checkbox-label"><input type="checkbox" id="payDeposit" value="Partial deposit + balance at venue" checked> Partial deposit + balance at venue</label>
                </div>
            </div>
        </div>

        <div class="card">
            <span class="step-tag">STEP 03</span>
            <h2>Pain Section (Hero Copy)</h2>

            <div class="form-group">
                <label for="headline">Headline (Name the pain in one short line)</label>
                <input type="text" id="headline" value="Tired of waiting for DM replies just to order your fit?">
            </div>

            <div class="form-group">
                <label for="subHeadline">Sub-headline (Supporting line)</label>
                <input type="text" id="subHeadline" value="Book your personal styling & custom fitting slot in 30 seconds.">
            </div>

            <div class="form-group">
                <label>Three Customer Frustrations</label>
                <input type="text" id="pain1" value="Pain 1: Delayed responses to Instagram DMs" style="margin-bottom: 8px;">
                <input type="text" id="pain2" value="Pain 2: Unclear availability for sizing & fitting slots" style="margin-bottom: 8px;">
                <input type="text" id="pain3" value="Pain 3: No instant confirmation for consultation slots">
            </div>
        </div>

        <div class="card">
            <span class="step-tag">STEP 04</span>
            <h2>Benefit & Trust Section</h2>

            <div class="form-group">
                <label for="valProp">Value Proposition</label>
                <input type="text" id="valProp" value="Choose your fashion service, pick your exact time slot, secure your deposit, and upgrade your style seamlessly.">
            </div>

            <div class="form-group">
                <label>Three Key Benefits</label>
                <input type="text" id="benefit1" value="Benefit 1: Instant calendar slot booking" style="margin-bottom: 8px;">
                <input type="text" id="benefit2" value="Benefit 2: 1-on-1 styling consultation with Vansh" style="margin-bottom: 8px;">
                <input type="text" id="benefit3" value="Benefit 3: Secure UPI & wallet checkout">
            </div>

            <div class="form-group">
                <label for="proof">Proof / Social Proof</label>
                <input type="text" id="proof" value="Loved by 500+ stylish clients | 4.9 Star Rating">
            </div>

            <div class="form-group">
                <label for="ctaText">Primary Call-To-Action (CTA) Button Text</label>
                <input type="text" id="ctaText" value="Book Your Fit Slot">
            </div>

            <div class="form-group">
                <label for="brandColor">Primary Brand Color</label>
                <input type="text" id="brandColor" value="Matte Black (#111111) with Neon Blue accent">
            </div>
        </div>

        <div class="card">
            <span class="step-tag">STEP 05</span>
            <h2>Layout Reference Map</h2>
            <ol>
                <li><strong>Hero:</strong> Headline + Sub-headline + CTA Button</li>
                <li><strong>Services:</strong> Pricing Table with direct "Book" buttons</li>
                <li><strong>Booking Widget:</strong> Interactive Time-slot & Date Picker</li>
                <li><strong>Benefits:</strong> Core key benefits section</li>
                <li><strong>Gallery / Trust:</strong> Photos, reviews, ratings, certifications</li>
                <li><strong>About:</strong> Staff profile & experience</li>
                <li><strong>FAQ:</strong> Cancellation policies, parking details, etc.</li>
                <li><strong>Contact & Hours:</strong> Address, Map Embed, Working Hours</li>
            </ol>
        </div>

        <div class="card">
            <span class="step-tag">STEP 06</span>
            <h2>Build Brief (Paste-Ready AI Prompt)</h2>
            <p class="hint">Fill out the fields above and click update to generate your prompt automatically.</p>
            
            <button type="button" onclick="generatePrompt()" style="margin-bottom: 15px;">Generate Prompt</button>

            <div class="prompt-box" id="promptContainer">Build a single-page website for vanshfits, a Clothing & Fashion Brand / Custom Styling.

HERO: Headline "Tired of waiting for DM replies just to order your fit?". Sub-headline "Book your personal styling & custom fitting slot in 30 seconds.". A primary button labeled "Book Your Fit Slot" that scrolls to booking.

SERVICES: Show a pricing table with these services: Custom Fit Fitting & Consultation (30 mins - ₹499), Personal Styling Session (60 mins - ₹1299), Wardrobe Makeover Session (90 mins - ₹2499).

BOOKING: Add a time-slot picker. Customer selects a service, sees available time slots for the next 14 days, picks one, and enters name + phone + email.

PAYMENT: After selecting a slot, collect payment via UPI / Deposit Collection. Show a confirmation screen and send a confirmation email.

TRUST SECTION: Show these benefits: Instant calendar slot booking, 1-on-1 styling consultation with Vansh, Secure UPI & wallet checkout. Include this proof: Loved by 500+ stylish clients | 4.9 Star Rating.

DESIGN: Use Matte Black (#111111) with Neon Blue accent as the primary color, on a clean, mobile-first single-page layout. Smooth scroll between sections.

CONTACT: Footer with address, phone number, working hours, and a map embed.</div>
        </div>

        <div class="card">
            <span class="step-tag">STEP 07</span>
            <h2>Package & Pricing Strategy</h2>

            <div class="form-group">
                <label for="offerName">Offer Name</label>
                <input type="text" id="offerName" value="vanshfits Booking Engine Setup">
            </div>

            <div class="form-group">
                <label for="packagePrice">Package Pricing</label>
                <input type="text" id="packagePrice" value="₹10,000 setup + ₹500/month hosting & support">
            </div>

            <div class="form-group">
                <label for="scopeIncluded">Included Scope vs Extras</label>
                <textarea id="scopeIncluded">Included: Full single-page site setup, 3 styling services pre-configured, UPI payment integration. Extra: Custom domain registration and photoshoot additions.</textarea>
            </div>
        </div>
    </form>
</div>

<script>
    function addServiceRow() {
        const table = document.getElementById('servicesTable').getElementsByTagName('tbody')[0];
        const newRow = table.insertRow();
        newRow.innerHTML = `
            <td><input type="text" class="srv-name"></td>
            <td><input type="number" class="srv-time"></td>
            <td><input type="number" class="srv-price"></td>
            <td>
                <select class="srv-deposit">
                    <option value="No">No</option>
                    <option value="Yes">Yes</option>
                </select>
            </td>
        `;
    }

    function generatePrompt() {
        // Collect business info
        const bizName = document.getElementById('bizName').value || '[Business Name]';
        const bizType = document.getElementById('bizType').value || '[Type of Business]';
        const headline = document.getElementById('headline').value || '[headline]';
        const subHeadline = document.getElementById('subHeadline').value || '[sub-headline]';
        const ctaText = document.getElementById('ctaText').value || '[CTA text]';
        const brandColor = document.getElementById('brandColor').value || '[brand color]';
        const proof = document.getElementById('proof').value || '[proof details]';

        // Collect services
        const names = document.querySelectorAll('.srv-name');
        const times = document.querySelectorAll('.srv-time');
        const prices = document.querySelectorAll('.srv-price');
        let serviceList = [];

        for (let i = 0; i < names.length; i++) {
            if (names[i].value.trim() !== '') {
                serviceList.push(`${names[i].value} (${times[i].value || '0'} mins - ₹${prices[i].value || '0'})`);
            }
        }
        const serviceString = serviceList.length > 0 ? serviceList.join(', ') : '[list of services]';

        // Collect payment methods
        let paymentMethods = [];
        if (document.getElementById('payCard').checked) paymentMethods.push('Stripe');
        if (document.getElementById('payUpi').checked) paymentMethods.push('UPI');
        if (document.getElementById('payVenue').checked) paymentMethods.push('Pay at Venue');
        if (document.getElementById('payDeposit').checked) paymentMethods.push('Deposit Collection');
        const paymentString = paymentMethods.length > 0 ? paymentMethods.join(' / ') : '[Stripe / UPI]';

        // Collect benefits
        const b1 = document.getElementById('benefit1').value;
        const b2 = document.getElementById('benefit2').value;
        const b3 = document.getElementById('benefit3').value;
        let benefits = [b1, b2, b3].filter(Boolean).join(', ');
        if (!benefits) benefits = '[3 key benefits]';

        // Build prompt output
        const promptText = 
`Build a single-page website for ${bizName}, a ${bizType}.

HERO: Headline "${headline}". Sub-headline "${subHeadline}". A primary button labeled "${ctaText}" that scrolls to booking.

SERVICES: Show a pricing table with these services: ${serviceString}.

BOOKING: Add a time-slot picker. Customer selects a service, sees available time slots for the next 14 days, picks one, and enters name + phone + email.

PAYMENT: After selecting a slot, collect payment via ${paymentString}. Show a confirmation screen and send a confirmation email.

TRUST SECTION: Show these benefits: ${benefits}. Include this proof: ${proof}.

DESIGN: Use ${brandColor} as the primary color, on a clean, mobile-first single-page layout. Smooth scroll between sections.

CONTACT: Footer with address, phone number, working hours, and a map embed.`;

        document.getElementById('promptContainer').innerText = promptText;
    }
</script>

</body>
</html>
