# EvidenceFlow

**Privacy-first recruitment evidence management and document intelligence.**

EvidenceFlow is an open-development, browser-based application designed to organise recruitment evidence, manage vacancies and candidate submissions, and support auditable document review and compliance preparation.

The project prioritises **local processing, evidence traceability, human oversight and data portability**.

> **Development status:** Pre-production. EvidenceFlow is undergoing architectural consolidation and is not yet approved for processing real candidate information.

## Vision

EvidenceFlow aims to provide a secure workspace in which recruitment teams can manage multiple vacancies and their associated candidates without transferring sensitive recruitment documents to a central processing service.

The application is designed to combine structured recruitment workflows with browser-local document processing and optional on-device AI assistance.

## Planned capabilities

### Vacancy and candidate management
- Manage multiple vacancies within a single project.
- Track agency submissions independently.
- Record rates, supporting evidence and departmental decisions.
- Reconcile updates without losing historical information.
- Manage outstanding approvals, communications and follow-ups.

### Document intelligence
- Process PDF, ZIP, DOCX and image documents locally.
- Extract text using browser-local OCR.
- Identify and classify document types.
- Preserve original files and page-level provenance.
- Support human verification and correction.
- Introduce optional browser-local AI classification, with hardware acceleration where available.

### Evidence and compliance
- Maintain auditable evidence records and review decisions.
- Prepare CV and reference approval packs.
- Organise supporting compliance documents.
- Apply versioned, deterministic validation rules.
- Generate reviewed outputs without automatically approving candidates.

### Portable project management
- Maintain multiple vacancies and candidates within a single working project.
- Save working information locally.
- Export a complete, versioned project archive.
- Restore previous sessions without unnecessarily repeating completed processing.
- Verify source integrity and reject incompatible or corrupted project files.

### Privacy and security
- Keep candidate documents, extracted information and working records on the user's device.
- Avoid cloud-based processing of confidential recruitment information.
- Permit only explicitly approved, non-identifying templates, layouts and reference rules to synchronise.
- Treat uploaded documents and AI-generated classifications as untrusted.
- Require human approval for consequential recruitment and compliance decisions.

## Architecture

EvidenceFlow is transitioning towards a consolidated, browser-local architecture.

The unified development archive currently contains React, TypeScript, Cloudflare Worker and D1/R2 components, together with architectural documentation from an earlier Blazor WebAssembly implementation.

These components are undergoing review. The existing server-side candidate-storage paths do **not** satisfy the intended privacy model and must not be used with real recruitment records.

The target architecture separates:

- **Browser:** User interface, sensitive records, OCR, document classification, local AI, project storage and exports.
- **Hosted service:** Application delivery, approved reference materials, versioned templates and updates.
- **Project archive:** User-controlled, locally stored backup and recovery of the working session.

A final consolidated implementation and deployment model have not yet been released.

## Current development status

The unified prototype includes implementations of vacancy management, agency submission tracking, rate comparisons, manual approvals, communication drafting and related workflow tests.

The repository also contains earlier architecture and planning material describing browser-local processing, portable project recovery and document intelligence.

These capabilities have not yet been verified as a single integrated application. Full project restoration, production document processing and local AI inference remain development objectives.

## Development

The current React prototype uses Node.js, npm, Vite, TypeScript and Wrangler.

After the consolidated source has been reviewed, the development workflow will be documented here with verified installation, build and test instructions.

**Use synthetic data only during development.**

## Project principles

1. **Privacy by design:** Sensitive candidate information must remain on the workstation.
2. **Evidence over assumption:** Decisions must be traceable to their original supporting material.
3. **Human authority:** AI can assist with extraction and classification but must not determine recruitment suitability or compliance approval.
4. **Portability:** Users must be able to export and recover their complete working session.
5. **Security:** Untrusted documents, archives and model outputs require strict validation.
6. **Accessibility:** Core functionality should remain usable through accessible, keyboard-operable browser interfaces.
7. **Transparency:** Implemented capabilities, experimental features and outstanding limitations must be clearly distinguished.

## Project status and contributions

EvidenceFlow is under active development and architectural review.

Issues and technical feedback are welcome. Contributions should preserve the browser-local privacy boundary and avoid including real candidate information, confidential documents, credentials or proprietary organisational materials.

## Licensing and third-party materials

A project licence has not yet been selected.

Public repository visibility does not itself grant permission to reuse, redistribute or modify the original project code.

Third-party dependencies and their respective licences must be respected. NHS and other organisational names, logos, trademarks and supplied artwork remain subject to their owners' rights and are not automatically licensed for reuse.

---

**EvidenceFlow — Every decision backed by evidence.**
