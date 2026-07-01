# 🔐 SECURITY NOTICE

This repository contains a template environment file (`.env.example`) 
that shows the required format for configuration variables.

## ⚠️  IMPORTANT SECURITY INFORMATION:

- **DO NOT** use the example values in production
- **DO NOT** commit real credentials to version control
- **ALWAYS** keep your `.env` file in `.gitignore`
- **ONLY** the `.env.example` file is committed to the repository

## 🛡️  What's Safe vs Unsafe:

✅ SAFE: Public wallet addresses (like: sphere1...)
❌ UNSAFE: Private keys, recovery phrases, auth tokens

## 🔍  Verification:

You can verify that no real credentials are committed by checking:
1. `.gitignore` includes `.env` files
2. No `.env` file exists in the repository
3. All sensitive values are placeholders in `.env.example`

For questions about security, contact the repository owner.
