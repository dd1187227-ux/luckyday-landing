# luckyday-landing
Lucky Day landing page
      <CTABanner />

      <Terms />

      <Features />

      <p className="trust">Trusted by thousands • Secure & verified • Available on Android</p>
    </div>

    <footer>
      <p>Need help? Contact us on Telegram: <a href={process.env.NEXT_PUBLIC_TELEGRAM} target="_blank" rel="noreferrer">Join TG</a></p>
      <p style={{marginTop:8,color:'#999'}}>© Lucky Day. Privacy & data handled as per our <a href={process.env.NEXT_PUBLIC_FULL_TERMS_LINK || '#'} target="_blank" rel="noreferrer">Privacy Policy</a>.</p>
    </footer>
  </div>

  <style jsx>{`
    .container{max-width:720px;margin:0 auto;padding:18px;font-family:Arial,Helvetica,sans-serif}
    .hero{background:#fff;border-radius:12px;padding:18px;box-shadow:0 4px 20px rgba(0,0,0,0.06);text-align:center}
    .logo{height:56px;margin-bottom:8px}
    h1{font-size:20px;margin:6px 0;color:#0b72ff}
    .lead{font-size:15px;margin:8px 0 16px;color:#333}
    .badge{display:inline-block;background:#ffefc2;color:#a66b00;padding:6px 10px;border-radius:20px;font-weight:600;margin-bottom:12px}
    .screenshot{width:100%;border-radius:10px;margin-top:12px}
    .steps{display:flex;gap:8px;margin:12px 0;flex-wrap:wrap;justify-content:center}
    .step{background:#fff;border-radius:10px;padding:10px 12px;flex:1 1 30%;min-width:120px;box-shadow:0 2px 8px rgba(0,0,0,0.04);text-align:center}
    .step strong{display:block;font-size:14px;color:#111;margin-bottom:6px}
    .btn{padding:12px 16px;border-radius:10px;font-weight:700;border:0;cursor:pointer;text-decoration:none;display:inline-block}
    .btn-primary{background:#0b72ff;color:#fff;box-shadow:0 6px 16px rgba(11,114,255,0.18)}
    .btn-secondary{background:#fff;border:1px solid #0b72ff;color:#0b72ff}
    .features{margin:18px 0;display:grid;grid-template-columns:1fr 1fr;gap:8px}
    .feature{background:#fff;padding:12px;border-radius:10px;box-shadow:0 2px 8px rgba(0,0,0,0.03);font-size:14px}
    .trust{font-size:13px;color:#666;margin-top:10px;text-align:center}
    footer{font-size:12px;color:#666;margin-top:18px;text-align:center}
    .terms-block{margin-top:12px;font-size:13px;color:#444}
    @media(min-width:720px){.container{padding:28px}h1{font-size:24px}}
  `}</style>
</Layout>
