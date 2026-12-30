# Accessible Lightning UI

Target WCAG 2.1 AA when required by the project. Prefer Lightning base components and SLDS patterns, but verify the assembled experience rather than assuming component choice guarantees conformance.

| Area | Design and test |
|---|---|
| Keyboard | Logical tab order, visible focus, no traps |
| Screen reader | Accessible names, labels, meaningful headings and status announcements |
| Contrast | 4.5:1 normal text, 3:1 large text; applicable non-text contrast 3:1 |
| Forms | Associate errors and instructions with inputs; do not rely on color alone |
| Dialogs | Move focus appropriately, contain modal focus and restore it on close |
| Responsive UI | Test zoom, reflow and content clipping |

Use semantic HTML before adding ARIA. Avoid positive tabindex and unnecessary custom widgets. Test keyboard-only, screen reader and automated scans; record criterion, reproduction, impact and remediation. Automated scans alone cannot establish WCAG compliance.
