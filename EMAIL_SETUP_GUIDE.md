# 📧 Contact Form Email Setup Guide

Your contact form is now configured to send emails to **riverajohnmark200@gmail.com** using EmailJS.

## 🚀 Setup Instructions (5 minutes)

### Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com](https://www.emailjs.com)
2. Click **"Sign Up"** (it's FREE)
3. Sign up with your Google account or email

### Step 2: Add Email Service

1. In your EmailJS dashboard, click **"Email Services"**
2. Click **"Add New Service"**
3. Choose **"Gmail"** 
4. Click **"Connect Account"**
5. Sign in with **riverajohnmark200@gmail.com**
6. Copy the **Service ID** (looks like: `service_xxxxxxx`)

### Step 3: Create Email Template

1. Go to **"Email Templates"** in the dashboard
2. Click **"Create New Template"**
3. Use this template content:

**Template Settings:**
- Template Name: `Portfolio Contact Form`

**Email Template Content:**
```
Subject: New Portfolio Contact from {{from_name}}

From: {{from_name}}
Email: {{from_email}}

Message:
{{message}}

---
This message was sent from your portfolio contact form.
```

**To Email:** `riverajohnmark200@gmail.com`

4. Click **"Save"**
5. Copy the **Template ID** (looks like: `template_xxxxxxx`)

### Step 4: Get Public Key

1. Go to **"Account"** → **"General"** in the sidebar
2. Copy your **Public Key** (looks like: `xxxxxxxxxxxxxxxxxxx`)

### Step 5: Update Your Code

Open `script.js` and replace these three values around **line 91-99**:

```javascript
// Replace this line:
emailjs.init('YOUR_PUBLIC_KEY');
// With:
emailjs.init('your_actual_public_key_here');

// Replace this line:
emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', contactForm)
// With:
emailjs.sendForm('service_xxxxxxx', 'template_xxxxxxx', contactForm)
```

### Step 6: Test It!

1. Open your portfolio in a browser
2. Fill out the contact form
3. Click "Send Message"
4. Check **riverajohnmark200@gmail.com** for the email!

## 📝 Example Configuration

Your `script.js` should look like this after setup:

```javascript
// Initialize EmailJS with your Public Key
emailjs.init('Abc123XyZ456DefGhi'); // Your actual public key

contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const submitBtn = document.getElementById('submitBtn');
    const originalBtnText = submitBtn.innerHTML;
    
    submitBtn.disabled = true;
    submitBtn.innerHTML = '<span>Sending...</span><i class="fas fa-spinner fa-spin"></i>';
    
    // Use your actual Service ID and Template ID
    emailjs.sendForm('service_abc123', 'template_xyz789', contactForm)
        .then(() => {
            showNotification('Message sent successfully! I\'ll get back to you soon.', 'success');
            contactForm.reset();
            submitBtn.disabled = false;
            submitBtn.innerHTML = originalBtnText;
        }, (error) => {
            console.error('EmailJS Error:', error);
            showNotification('Failed to send message. Please try again or email me directly.', 'error');
            submitBtn.disabled = false;
            submitBtn.innerHTML = originalBtnText;
        });
});
```

## ✨ Features Included

✅ Real email sending to your Gmail
✅ Loading spinner while sending
✅ Success/error notifications
✅ Form validation
✅ Button disabled during send
✅ Automatic form reset on success
✅ 100% FREE (EmailJS free tier: 200 emails/month)

## 🔧 Troubleshooting

**Form not sending?**
- Check browser console (F12) for errors
- Verify all three IDs are correct (Public Key, Service ID, Template ID)
- Make sure you're connected to the internet
- Check EmailJS dashboard for error logs

**Not receiving emails?**
- Check spam folder
- Verify the "To Email" in template is `riverajohnmark200@gmail.com`
- Check EmailJS usage limits (free tier: 200/month)

**Need help?**
- EmailJS Documentation: https://www.emailjs.com/docs/
- EmailJS Support: support@emailjs.com

## 🎉 That's It!

Your portfolio contact form will now send real emails to your Gmail address!
