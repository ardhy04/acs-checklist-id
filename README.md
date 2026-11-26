# Checklist ACS Bahasa Indonesia

Workbook verifikasi kontrol runtime AI agent berdasarkan **OWASP GenAI Security Project Agent Control Standard (ACS)**. Checklist ini mengikuti format [Checklist AISVS Bahasa Indonesia](https://github.com/ardhy04/aisvs-checklist-id) dan bisa digunakan bersama AISVS dalam satu asesmen.

[Unduh workbook OWASP ACS v0.1.5 (.xlsx)](OWASP-ACS-v0.1.5-Checklist-ID.xlsx)

## Cakupan

Workbook memuat **31 butir verifikasi** untuk ACS-Core dan enam profil tambahan. Setiap butir mencantumkan tingkat kewajiban, kriteria lulus, rujukan, dan contoh bukti. ID seperti `CORE-04` dan `PROV-02` adalah ID lokal untuk pelaporan.

Checklist mengikuti rilis **v0.1.5** pada commit `e2519b99ef0fc9bca7ee6d37e0ac0aa0234f1780`, dengan versi protokol dan skema **v0.1.0**. Hasil pengisian mendokumentasikan cakupan dan bukti asesmen. Untuk menyusun klaim kesesuaian, gunakan [Conformance Claim Template](https://github.com/GenAI-Security-Project/agent-control-standard/blob/e2519b99ef0fc9bca7ee6d37e0ac0aa0234f1780/docs/spec/conformance-claim-template.md).

## Cara menggunakan

1. Isi **Identitas Pengujian** dengan deployment, peran Observed Agent dan Guardian, profil, serta cakupan yang diuji.
2. Buka **Checklist Pengujian**, lalu filter berdasarkan profil atau tingkat kewajiban. Isi **Status**, **Catatan**, dan **Bukti** per ID.
3. Catat hasil yang perlu ditindaklanjuti di **Ringkasan Temuan**. Gunakan ID ACS untuk menelusuri kriteria terkait.
4. Gunakan tab **Referensi** untuk membuka pasal sumber. Simpan bukti yang memuat informasi sensitif di penyimpanan internal.

Workbook telah diperiksa di **LibreOffice Calc**. Pemeriksaan mencakup pembukaan keempat tab, filter profil, dan uji ketik pada kolom Status untuk nilai yang valid maupun di luar daftar.

## Rujukan

- [Rilis OWASP ACS v0.1.5](https://github.com/GenAI-Security-Project/agent-control-standard/releases/tag/v0.1.5)
- [Conformance Profiles](https://github.com/GenAI-Security-Project/agent-control-standard/blob/e2519b99ef0fc9bca7ee6d37e0ac0aa0234f1780/docs/spec/conformance.md)
- [Instrument Specification](https://github.com/GenAI-Security-Project/agent-control-standard/blob/e2519b99ef0fc9bca7ee6d37e0ac0aa0234f1780/docs/spec/instrument/specification.md)

## Atribusi dan lisensi

Workbook ini adalah adaptasi komunitas dari **OWASP GenAI Security Project Agent Control Standard (ACS)**. Copyright 2025–2026 The OWASP GenAI Security Project and the ACS contributors. Perubahan mencakup alih bahasa, perumusan kriteria verifikasi, ID lokal, contoh bukti, dan tata letak Excel. [NOTICE sumber](https://github.com/GenAI-Security-Project/agent-control-standard/blob/e2519b99ef0fc9bca7ee6d37e0ac0aa0234f1780/NOTICE)

Dokumentasi dan adaptasi prosa di repo ini tersedia dengan lisensi [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE).
