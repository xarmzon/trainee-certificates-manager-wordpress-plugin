# Trainee Certificates Manager

A lightweight WordPress plugin for managing trainee records and issuing verifiable certificates with downloadable PDF support.

The plugin allows administrators to register trainees, assign one or more courses, generate unique certificate numbers, and verify certificates from a public page. Certificates can also be downloaded as printable PDFs.

---

# Features

- Trainee management using a custom post type
- Certificate verification page for public users
- Automatic QR code generation for certificate verification
- Downloadable PDF certificates
- Bulk trainee import via CSV
- Searchable trainee list in the WordPress admin
- Elementor-compatible verification page
- Multiple courses per trainee
- Certificate number based verification

---

# Plugin Folder Structure

```text
trainee-certificates-manager/
├── trainee-certificates-manager.php   # Main plugin file
├── admin/                             # WordPress admin screens
│   ├── admin-columns.php              # Extra columns in the trainee list
│   ├── admin-filter.php               # Certificate number filter
│   ├── admin-search.php               # Trainee search
│   ├── csv-export.php                 # Export page
│   ├── csv-import.php                 # Import page
│   ├── meta-box.php                   # Training details form
│   └── post-type.php                  # Trainee post type
├── assets/                            # Logo, signature and certificate background
├── certificates/
│   ├── certificate-template.php       # Certificate layout for the PDF
│   └── test/                          # Sample certificate page
├── core/
│   ├── ajax-verify.php                # Certificate search
│   └── pdf-generator.php              # PDF creation
├── elementor/
│   └── verify-widget.php              # Elementor verification widget
├── public/                            # Public verification page
│   ├── shortcode.php
│   ├── verify.css
│   └── verify.js
├── utils/
│   └── qr-generator.php               # QR code link
└── vendor/
    └── dompdf/                        # PDF library
```

---

# Installation

### Install Plugin

1. Upload the plugin folder to: /wp-content/plugins/
2. Activate the plugin from the WordPress dashboard.

# Admin Usage

Navigate to: Dashboard → Trainees

You can:

- Add a new trainee
- Enter trainee full name
- Add courses
- Enter certificate number
