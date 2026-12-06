<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Elite Global Courier | Admin</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 20px;
  background: #08172e;
  font-family: Arial, sans-serif;
  color: #172b4d;
}

.login-box, .admin-box {
  max-width: 950px;
  margin: 25px auto;
  background: white;
  padding: 24px;
  border-radius: 10px;
}

.login-box {
  max-width: 400px;
  margin-top: 80px;
}

h1, h2, h3, h4 { color: #102b60; }

.login-box h2, .admin-heading {
  text-align: center;
}

input, select, textarea {
  width: 100%;
  padding: 12px;
  margin: 7px 0 15px;
  border: 1px solid #c9a13b;
  border-radius: 5px;
  font-size: 15px;
}

textarea { min-height: 65px; }

button {
  background: #c9a13b;
  color: #102b60;
  border: none;
  border-radius: 5px;
  padding: 13px 18px;
  font-weight: bold;
  cursor: pointer;
  margin: 6px 4px 6px 0;
}

button:hover { background: #e4bd57; }

.blue-button {
  background: #102b60;
  color: white;
}

#message { color: #b3261e; }

#dashboard { display: none; }

.admin-heading {
  border-bottom: 3px solid #c9a13b;
  padding-bottom: 15px;
}

.form-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
}

.form-section {
  margin-top: 20px;
}

#receiptPreview {
  display: none;
  margin-top: 35px;
}

.receipt {
  background: white;
  color: #172b4d;
  padding: 28px;
  border-top: 7px solid #102b60;
  font-family: Arial, sans-serif;
}

.receipt-logo {
  text-align: center;
  padding-bottom: 15px;
  border-bottom: 2px solid #c9a13b;
}

.receipt-logo img {
  width: 155px;
  max-width: 80%;
  height: auto;
  object-fit: contain;
}

.company-name {
  color: #102b60;
  font-size: 23px;
  font-weight: bold;
  letter-spacing: 2px;
  margin: 8px 0;
}

.tracking-link {
  font-size: 12px;
  overflow-wrap: anywhere;
  color: #102b60;
}

.receipt-title {
  text-align: center;
  color: #102b60;
  margin: 24px 0;
  letter-spacing: 2px;
}

.receipt-dates {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  padding-bottom: 15px;
  border-bottom: 1px solid #c9a13b;
}

.receipt-dates p {
  font-size: 12px;
  line-height: 1.6;
}

.receipt-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.receipt-section {
  margin-top: 20px;
  min-width: 0;
}

.receipt-section h4 {
  color: #102b60;
  border-bottom: 1px solid #c9a13b;
  padding-bottom: 8px;
  letter-spacing: 1px;
}

.receipt-section p {
  font-size: 13px;
  line-height: 1.7;
  overflow-wrap: anywhere;
}

.receipt-total {
  font-size: 17px !important;
  font-weight: bold;
  color: #102b60;
  border-top: 1px solid #c9a13b;
  padding-top: 10px;
}

.authorization {
  text-align: center;
  margin-top: 35px;
  border-top: 1px solid #c9a13b;
  padding-top: 15px;
}

.signature-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
  margin-top: 30px;
  font-size: 12px;
}

.signature-line {
  border-top: 1px solid #172b4d;
  padding-top: 8px;
}

.customs-note {
  text-align: center;
  font-size: 12px;
  line-height: 1.7;
  margin-top: 25px;
  border-top: 1px solid #c9a13b;
  padding-top: 15px;
}

.receipt-footer {
  text-align: center;
  color: #102b60;
  font-weight: bold;
  margin-top: 25px;
}

@media(max-width: 650px) {
  .form-columns, .receipt-columns {
    grid-template-columns: 1fr;
    gap: 5px;
  }

  .receipt-dates {
    grid-template-columns: 1fr;
    gap: 0;
  }

  .receipt { padding: 17px; }
  body { padding: 8px; }
  .login-box, .admin-box { padding: 17px; }
}

@media print {
  body {
    background: white;
    padding: 0;
    margin: 0;
  }

  .login-box, #dashboard, .no-print {
    display: none !important;
  }

  #receiptPreview {
    display: block !important;
    margin: 0;
  }

  .receipt {
    border-top: 5px solid #102b60;
    padding: 15px;
  }

  @page {
    size: A4;
    margin: 12mm;
  }
}
</style>
</head>

<body>

<div class="login-box" id="loginBox">
  <h2>ELITE GLOBAL COURIER</h2>
  <p style="text-align:center">Administrator Login</p>

  <label>Admin Email</label>
  <input id="email" type="email" placeholder="Enter admin email">

  <label>Password</label>
  <input id="password" type="password" placeholder="Enter password">

  <button id="loginBtn" style="width:100%">Sign In</button>
  <p id="message"></p>
</div>

<div class="admin-box" id="dashboard">
  <div class="admin-heading">
    <h2>ELITE GLOBAL COURIER</h2>
    <p>Administrator Dashboard</p>
  </div>

  <h3>Create Shipment Receipt</h3>
  <p>Enter the correct shipment and payment information below.</p>

  <div class="no-print">

    <div class="form-columns">
      <div class="form-section">
        <h4>Receipt Information</h4>

        <label>Receipt Number</label>
        <input id="receiptNumber" placeholder="Receipt number">

        <label>Tracking Number</label>
        <input id="trackingNumber" placeholder="Tracking number">

        <label>Date of Receipt</label>
        <input id="receiptDate" type="date">

        <label>Shipment Date</label>
        <input id="shipmentDate" type="date">

        <label>Expected Delivery Date</label>
        <input id="deliveryDate" type="date">
      </div>

      <div class="form-section">
        <h4>Sender Information</h4>

        <label>Full Name</label>
        <input id="senderName" placeholder="Sender full name">

        <label>Full Address</label>
        <textarea id="senderAddress" placeholder="Sender full address"></textarea>

        <label>Phone Number</label>
        <input id="senderPhone" placeholder="Sender phone number">
      </div>
    </div>

    <div class="form-columns">
      <div class="form-section">
        <h4>Recipient Information</h4>

        <label>Full Name</label>
        <input id="recipientName" placeholder="Recipient full name">

        <label>Full Address</label>
        <textarea id="recipientAddress" placeholder="Recipient full address"></textarea>

        <label>Phone Number</label>
        <input id="recipientPhone" placeholder="Recipient phone number">
      </div>

      <div class="form-section">
        <h4>Package Information</h4>

        <label>Package Description</label>
        <textarea id="packageDescription" placeholder="Describe the package"></textarea>

        <label>Weight</label>
        <input id="weight" placeholder="Package weight">

        <label>Destination</label>
        <input id="destination" placeholder="Destination">

        <label>Shipment Status</label>
        <select id="shipmentStatus">
          <option value="">Select status</option>
          <option>Shipment received</option>
          <option>Processing</option>
          <option>In transit</option>
          <option>Out for delivery</option>
          <option>Delivered</option>
        </select>
      </div>
    </div>

    <div class="form-section">
      <h4>Payment Information</h4>

      <label>Delivery Charges</label>
      <input id="deliveryCharges" placeholder="Enter amount">

      <label>Other Applicable Fees</label>
      <input id="otherFees" placeholder="Enter amount or None">

      <label>Total Amount Paid</label>
      <input id="totalPaid" placeholder="Enter amount">

      <label>Payment Status</label>
      <select id="paymentStatus">
        <option value="">Select payment status</option>
        <option>Paid</option>
        <option>Partially Paid</option>
        <option>Unpaid</option>
      </select>
    </div>

    <div class="form-section">
      <h4>Authorization</h4>

      <label>Sender's Signature / Name</label>
      <input id="senderSignature" placeholder="Sender signature or name">

      <label>Authorized Company Representative</label>
      <input id="companySignature" placeholder="Representative name">
    </div>

    <button class="blue-button" id="generateBtn">
      Generate Receipt Preview
    </button>

    <button id="logoutBtn">Sign Out</button>
  </div>

  <div id="receiptPreview">
    <div class="receipt">

      <div class="receipt-logo">
        <img src="logo.png" alt="Elite Global Courier Logo"
             onerror="this.style.display='none'">

        <div class="company-name">ELITE GLOBAL COURIER</div>
        <p class="tracking-link">Track your shipment:</p>
        <a class="tracking-link"
           href="https://britonmiracle-create.github.io/elite-global-diplomatic-courier/">
          https://britonmiracle-create.github.io/elite-global-diplomatic-courier/
        </a>
      </div>

      <h2 class="receipt-title">SHIPMENT RECEIPT</h2>

      <div class="receipt-dates">
        <p><b>Receipt Number:</b><br><span id="p_receiptNumber"></span></p>
        <p><b>Tracking Number:</b><br><span id="p_trackingNumber"></span></p>
        <p><b>Date of Receipt:</b><br><span id="p_receiptDate"></span></p>
        <p><b>Shipment Date:</b><br><span id="p_shipmentDate"></span></p>
        <p><b>Expected Delivery:</b><br><span id="p_deliveryDate"></span></p>
      </div>

      <div class="receipt-columns">

        <div>
          <div class="receipt-section">
            <h4>RECIPIENT INFORMATION</h4>
            <p><b>Full Name:</b> <span id="p_recipientName"></span></p>
            <p><b>Full Address:</b> <span id="p_recipientAddress"></span></p>
            <p><b>Phone Number:</b> <span id="p_recipientPhone"></span></p>
          </div>

          <div class="receipt-section">
            <h4>PAYMENT SUMMARY</h4>
            <p><b>Delivery Charges:</b> <span id="p_deliveryCharges"></span></p>
            <p><b>Other Applicable Fees:</b> <span id="p_otherFees"></span></p>
            <p class="receipt-total">Total Amount Paid: <span id="p_totalPaid"></span></p>
            <p><b>Payment Status:</b> <span id="p_paymentStatus"></span></p>
          </div>
        </div>

        <div>
          <div class="receipt-section">
            <h4>SENDER INFORMATION</h4>
            <p><b>Full Name:</b> <span id="p_senderName"></span></p>
            <p><b>Full Address:</b> <span id="p_senderAddress"></span></p>
            <p><b>Phone Number:</b> <span id="p_senderPhone"></span></p>
          </div>

          <div class="receipt-section">
            <h4>PACKAGE INFORMATION</h4>
            <p><b>Description:</b> <span id="p_packageDescription"></span></p>
            <p><b>Weight:</b> <span id="p_weight"></span></p>
            <p><b>Destination:</b> <span id="p_destination"></span></p>
            <p><b>Shipment Status:</b> <span id="p_shipmentStatus"></span></p>
          </div>
        </div>

      </div>

      <div class="authorization">
        <h4>AUTHORIZATION</h4>

        <div class="signature-row">
          <div class="signature-line">
            Sender's Signature<br>
            <b id="p_senderSignature"></b>
          </div>

          <div class="signature-line">
            Authorized Company Representative's Signature<br>
            <b id="p_companySignature"></b>
          </div>
        </div>
      </div>

      <div class="customs-note">
        Any customs duties or clearance fees assessed by the relevant
        authorities, if applicable, must be settled by the recipient
        before delivery.
      </div>

      <div class="receipt-footer">
        Thank you for choosing Elite Global Courier.
      </div>

    </div>

    <div class="no-print" style="text-align:center; margin-top:20px">
      <button onclick="window.print()">Print / Save as PDF</button>
      <button class="blue-button" onclick="editReceipt()">Edit Receipt</button>
    </div>
  </div>
</div>

<script>
const SUPABASE_URL = "https://wsuypphdvupcmqgduely.supabase.co";
const SUPABASE_KEY = "sb_publishable_rkvP6lk0jgxgvkxcXQh1Fw_L6EMkfmu";

const client = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_KEY
);

const loginBox = document.getElementById("loginBox");
const dashboard = document.getElementById("dashboard");
const message = document.getElementById("message");

function showLogin() {
  loginBox.style.display = "block";
  dashboard.style.display = "none";
}

function showDashboard() {
  loginBox.style.display = "none";
  dashboard.style.display = "block";
}

document.getElementById("loginBtn").onclick = async function() {
  message.textContent = "Signing in...";

  const email = document.getElementById("email").value.trim();
  const password = document.getElementById("password").value;

  const { error } = await client.auth.signInWithPassword({
    email,
    password
  });

  if (error) {
    message.textContent = error.message;
  } else {
    message.textContent = "";
    showDashboard();
  }
};

document.getElementById("logoutBtn").onclick = async function() {
  await client.auth.signOut();
  showLogin();
};

client.auth.getSession().then(({ data, error }) => {
  if (!error && data.session) showDashboard();
  else showLogin();
});

client.auth.onAuthStateChange((_event, session) => {
  if (session) showDashboard();
  else showLogin();
});

function getValue(id) {
  return document.getElementById(id).value.trim() || "Not provided";
}

function setPreview(id, value) {
  document.getElementById("p_" + id).textContent = value;
}

document.getElementById("generateBtn").onclick = function() {
  const fields = [
    "receiptNumber",
    "trackingNumber",
    "receiptDate",
    "shipmentDate",
    "deliveryDate",
    "senderName",
    "senderAddress",
    "senderPhone",
    "recipientName",
    "recipientAddress",
    "recipientPhone",
    "packageDescription",
    "weight",
    "destination",
    "shipmentStatus",
    "deliveryCharges",
    "otherFees",
    "totalPaid",
    "paymentStatus",
    "senderSignature",
    "companySignature"
  ];

  fields.forEach(id => {
    setPreview(id, getValue(id));
  });

  document.getElementById("receiptPreview").style.display = "block";

  document.getElementById("receiptPreview").scrollIntoView({
    behavior: "smooth"
  });
};

function editReceipt() {
  document.getElementById("receiptPreview").style.display = "none";
  document.getElementById("dashboard").scrollIntoView({
    behavior: "smooth"
  });
}
</script>

</body>
</html>
