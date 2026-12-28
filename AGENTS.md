# HR attendance page

The application source is `index.htm` at the repository root. It contains the attendance UI, styles and browser JavaScript. Make page changes in this file and keep this filename.

Production: https://s.rs.my/hr/

The production server polls the public GitHub repository's `main` branch once per minute and publishes `index.htm` as `/home/srsmy/webapps/paygateapi/hr/index.php`. No GitHub Actions workflow or GitHub Pages deployment is required. Changes made on another branch become live after merging into `main`. Keep the repository public for the current server connection to work.

Before committing, run `php -l index.htm` when PHP is available, and check JavaScript syntax with Node when available. Check that changes preserve selfie capture, the single context-sensitive Clock In/Clock Out button, attendance history, and wage calculations unless the task specifically changes them. Attendance data and selfies are stored locally in the browser.

Do not commit server credentials or attendance records. The server deployer only publishes `index.htm`; additional assets require an explicit update to the deployment configuration.
