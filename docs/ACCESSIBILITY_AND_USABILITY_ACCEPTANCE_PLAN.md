# Accessibility and Usability Acceptance Plan

**Status:** Proposed acceptance and test plan — not approved as a compliance claim.  
**Prepared:** 21 December 2026  
**Target:** WCAG 2.2 Level AA for the first operator-facing web release, with task-based usability acceptance for operator workflows. External client review occurs outside the application in this release.

## 1. Purpose and scope

Turn the screen-map accessibility principles into observable tests. This plan covers the responsive first-release application used by the authenticated platform operator. It includes keyboard-only use, screen-reader semantics, visual contrast, reflow/zoom, forms, errors, focus, touch targets and the operator's recording of externally obtained client decisions. Future client-facing screens require a separate test pass.

WCAG 2.2 AA is the engineering target, not a certification or legal-compliance statement. Applicable local laws and contractual accessibility duties require separate review. Automated scans alone cannot prove conformance.

The app must not be described as accessible or WCAG-conformant until the implemented build has passed the defined manual and automated checks, defects have been fixed, and evidence is recorded.

## 2. Non-negotiable design rules

- Use semantic HTML landmarks, headings, buttons, links, lists, tables and form controls; do not imitate native controls with unlabeled clickable containers.
- Every interactive control has a programmatic name, role, state and value. Visible labels remain available where users need them.
- All functionality is operable by keyboard without a pointer; no keyboard trap.
- Focus order follows reading and task order. Focus is clearly visible and is not hidden behind sticky headers, dialogs or overlays.
- Colour is never the only way to communicate status, errors, approval state or required actions.
- Text and interactive components meet applicable WCAG contrast requirements.
- Text can resize to 200% without loss of content or function; content reflows at 320 CSS pixels without two-dimensional scrolling except where inherently necessary.
- Controls meet WCAG 2.2 AA minimum target size (24 by 24 CSS pixels) or a documented exception. Prefer 44 by 44 CSS pixels for primary touch actions where layout permits.
- Provide text alternatives for meaningful images; decorative images are ignored by assistive technology. Captions and media previews must not be the only way to understand a post.
- Forms identify required fields, explain expected formats, associate instructions/errors with fields, preserve entered values after validation failure and provide a clear correction path.
- Dynamic status updates (saved, submitted, approved, error, upload progress) are programmatically announced without unexpectedly moving focus.
- Motion/animation is restrained and respects reduced-motion preferences. No content flashes in a way that risks seizures.
- Responsive layouts do not remove essential actions or content at small screen sizes.
- Calendar movement is possible without drag-and-drop; provide list/agenda and keyboard-operable alternatives.
- Date, time and timezone are explicit; do not rely on ambiguous abbreviations or silently convert scheduled times.

## 3. WCAG 2.2 AA test catalogue

| ID | Requirement / WCAG reference | Test method | Pass condition |
|---|---|---|---|
| A11Y-01 | Text contrast (1.4.3) | Contrast analyser plus visual review | Normal text contrast at least 4.5:1; large text at least 3:1. |
| A11Y-02 | Non-text contrast (1.4.11) | Contrast analyser | Essential control boundaries, states and meaningful graphics at least 3:1 against adjacent colours. |
| A11Y-03 | Reflow (1.4.10) | Browser viewport at 320 CSS px; inspect core screens | No loss of information/function and no horizontal scrolling except inherently two-dimensional content. |
| A11Y-04 | Resize text (1.4.4) | Zoom/text resize to 200% | No clipped, overlapping or inaccessible text; actions remain usable. |
| A11Y-05 | Keyboard (2.1.1) and no keyboard trap (2.1.2) | Complete core journeys without mouse | Every action is operable; focus can enter/leave components and dialogs. |
| A11Y-06 | Focus visible (2.4.7) and not obscured (2.4.11) | Keyboard walkthrough with sticky headers/dialogs | Visible focus indicator; focused control is not entirely hidden by author-created content. |
| A11Y-07 | Focus order and headings (1.3.1, 2.4.3, 2.4.6) | Screen-reader and keyboard review | Logical landmarks, heading hierarchy, labels and focus order match the visual/task structure. |
| A11Y-08 | Target size (2.5.8) | Measure interactive targets and inspect exceptions | Targets are at least 24×24 CSS px or meet a documented WCAG exception; primary touch actions aim for 44×44. |
| A11Y-09 | Dragging alternative (2.5.7) | Move calendar items using keyboard and non-drag UI | Every drag operation has a single-pointer non-drag alternative and keyboard-accessible method. |
| A11Y-10 | Labels/instructions (3.3.2) and error identification (3.3.1) | Submit invalid and incomplete forms | Errors are identified in text, linked to fields, explained and correctable; no colour-only error. |
| A11Y-11 | Name, role, value (4.1.2) | Inspect controls with accessibility tree/screen reader | Custom controls expose correct accessible name, role, state and value; state changes are announced. |
| A11Y-12 | Status messages (4.1.3) | Trigger save, upload, approval and error updates | Status is programmatically exposed without requiring focus movement. |
| A11Y-13 | Images/media alternatives (1.1.1) | Inspect asset and post-review screens | Meaningful images have useful text alternatives; decorative images are ignored; media is not the only source of essential information. |
| A11Y-14 | Language of page/parts (3.1.1, 3.1.2) | Inspect document and language-switch behaviour | Primary page language and changed-language passages are identified correctly. |
| A11Y-15 | Motion and flashing (2.2.2, 2.3.1, 2.3.3 where applicable) | Review motion, autoplay and reduced-motion setting | No hazardous flashing; moving content can be paused where required; non-essential animation respects reduced motion. |

## 4. Task-based usability acceptance

Test with representative users or participants who have not been coached through the interface. Do not use only the person who built the feature.

### Platform operator tasks
1. Open the The SJ Academy workspace and identify what needs attention.
2. Add or correct a business fact and understand its source/confirmation status.
3. Review research evidence and distinguish observation, hypothesis, recommendation and unknown.
4. Prepare a strategy/calendar and record its external review status.
5. Create/edit a content draft and understand that saving a draft is not approval.
6. Prepare the exact review candidate for the named external client approver.
7. Record the client's approval or change request against the exact version, including evidence/reference.
8. Hand off only the exact approved version and understand a blocked handoff reason.

### Future client-facing tasks (not first-release application acceptance)
Client-facing portal tasks, in-app review, approval and reporting require a separately approved scope and their own accessibility/usability test plan.

### Usability pass conditions
- User completes the task without facilitator intervention for the primary path.
- User can identify the current workspace, role and relevant status.
- No critical task requires hidden knowledge of technical terms.
- No destructive or consequential action occurs through an ambiguous or accidental control.
- Error messages explain what happened and how to recover.
- Empty states distinguish no data from failed loading or unavailable provider data.
- Users can distinguish draft, submitted, changes requested, approved, handed off and published-confirmed states.
- No critical confusion exists between strategy/calendar approval and individual post approval.

Record task completion, time where useful, assistance required, observed errors, participant feedback and severity of usability defects. Do not use arbitrary universal speed targets before baseline testing.

## 5. Responsive and device coverage

At minimum, test:
- Narrow mobile viewport around 320 CSS px and a common modern phone width.
- Tablet portrait and landscape.
- Desktop at common laptop and wide-screen widths.
- Browser zoom at 200%.
- Keyboard-only use.
- Touch operation with no hover dependency.
- Orientation changes without losing unsaved work.

Core client review must work on mobile. Operator research/calendar/content editing must remain usable on tablet and desktop. Dense calendar grids must have an agenda/list alternative.

## 6. Assistive technology and test tooling

Use a combination of:
- Automated accessibility checks (for example axe-core integration in browser tests) as a defect-finding aid.
- Manual keyboard-only testing.
- Screen-reader testing with VoiceOver on supported Apple platforms and NVDA with a supported Windows browser when test access is available.
- Browser accessibility tree inspection.
- Contrast and target-size measurement.
- Real task-based usability sessions.

Tool choice and versions are to be selected after the stack and test environment are approved. No tool is installed or run by this document. Automated tools do not replace manual checks, and one screen reader/browser combination does not establish universal support.

## 7. Defect severity and release gate

- **Blocker:** Core task impossible for a user relying on keyboard or assistive technology; inaccessible approval/publishing control; keyboard trap; severe data loss or misdirected action caused by accessibility defect.
- **Critical:** Essential information/action unavailable or misleading for a significant user group; focus hidden; inaccessible form errors or status preventing task completion.
- **Major:** Significant difficulty or workaround required; contrast, reflow, labels or screen-reader announcements fail on important workflows.
- **Minor:** Limited inconvenience with a practical accessible alternative; still record and prioritise.

No open Blocker or Critical accessibility defect may remain for a release. Major defects require documented remediation or an explicit, time-limited risk decision; do not silently waive them.

## 8. Evidence record

For every test, record:
- Test ID and WCAG criterion where applicable.
- Build/commit, browser/OS/device and viewport.
- Assistive technology and version, if used.
- User role, workspace and synthetic test data.
- Steps, expected result and actual result.
- Pass/fail/blocked, defect ID and severity.
- Screenshot/video/log evidence with personal data removed.
- Tester, date and retest result.

Keep the test data synthetic until privacy and production gates are passed.

## 9. Founder decisions and limitations

- Confirm WCAG 2.2 AA as the target standard; this document recommends it.
- Confirm whether English-only is acceptable for first release and when Urdu/RTL will be required. If Urdu is included, test language tagging, RTL reading order, mixed-direction text, punctuation, dates, form alignment and keyboard navigation.
- Confirm which user groups can participate in usability testing and how accessibility feedback will be collected.
- Confirm whether mobile client review is a launch-critical workflow (recommended: yes).

This plan is an acceptance specification only. No UI, accessibility fix, audit, user test, screen-reader test or WCAG conformance assessment has been performed.


## 10. WCAG scope clarification

The catalogue above is a risk-based minimum for the product's primary workflows, not an exhaustive checklist of every WCAG 2.2 Level AA success criterion. A full criterion-by-criterion review must be completed against the final interface and content before making any conformance claim. Include at least these additional WCAG 2.2 AA checks where relevant:
- **3.3.7 Redundant Entry:** do not require users to re-enter information already supplied in the same process unless an allowed exception applies.
- **3.3.8 Accessible Authentication (Minimum):** authentication must not impose an unsupported cognitive-function test; provide an allowed accessible alternative where authentication is required.
- **2.2.2 Pause, Stop, Hide:** moving/blinking/scrolling content that starts automatically and lasts more than five seconds must have the required pause/stop/hide mechanism unless an exception applies.

WCAG 2.3.3 Animation from Interactions is Level AAA, not part of the AA baseline. Respecting reduced-motion preferences remains a recommended product-quality enhancement, but do not label that AAA criterion as an AA release requirement. WCAG 2.3.1 Three Flashes or Below remains a relevant AA safety check.
