# 🚀 Responsive Search Ads Generator (Claude Skills)

Generate **Responsive Search Ads (RSAs)** and **Sitelinks** at scale in minutes — not hours.  
This project provides Claude Skills + a Google Sheet workflow to automate ad creation from your landing page content.

---

## ✨ Example Outputs

<table>
  <tr>
    <td align="center">
      <img src="https://wismermarketing.ch/wp-content/uploads/2025/11/rsa-ai-generator-waterproof-jackets.png" width="523" />
      <br><b>Waterproof Jackets</b>
    </td>
    <td align="center">
      <img src="https://wismermarketing.ch/wp-content/uploads/2025/11/rsa-ai-generator-sweatpants.png" width="523" />
      <br><b>Sweatpants</b>
    </td>
    <td align="center">
      <img src="https://wismermarketing.ch/wp-content/uploads/2025/11/rsa-ai-generator-backpacks.png" width="523" />
      <br><b>Backpacks</b>
    </td>
  </tr>
</table>

---

## 📦 Files  
- **Claude Skills (ZIP):** https://github.com/thwismer/digital-marketing/releases/latest  
- **Google Sheet Template:** https://docs.google.com/spreadsheets/d/1bRMgwGCppoE0HiH4xJ03fOdZSA-vb4qGYqcYVsuCqd4/edit?usp=sharing

---

## ⚙️ Quick Workflow (5 Steps)

### 1️⃣ Enable & Upload the Skills  
Claude → **Settings → Capabilities → Enable Skills**  
Upload the RSA + Sitelinks Skill ZIPs.

### 2️⃣ Extract URLs & Page Content  
Use the Google Sheet to pull URLs and extract:
- Title tag  
- Meta description  
- H1  
- Main content (requires CSS selector)

For larger/JS-heavy sites: use **Screaming Frog** + “Content” extraction, then switch to the **Screamingfrog** sheet tab.

### 3️⃣ Export as CSV  
Your sheet now contains structured page data → export as CSV.

### 4️⃣ Ask Claude to Generate RSAs  
Upload the CSV to Claude → ask it to create RSAs.  
It returns full RSA rows (headlines, descriptions, paths).

### 5️⃣ Import Into Google Ads Editor  
Paste Claude’s output into Google Ads Editor and review.  
Also works for **Sitelinks** via the second sheet.

---

## 💬 Feedback  
Open an issue or share your ideas — happy to improve this workflow!
