# Sicherheitsprüfungen in CI

Die Workflow-Datei `security-baseline.yml` prüft PRs und die Integrationsbranches sowie täglich den Standardbranch. Die Prüfungen installieren oder starten die Anwendung nicht.

- Gitleaks: vollständige ausgecheckte Git-Historie, redigierte Ergebnisse.
- Trivy: erkannte Lockfiles einschließlich Entwicklungsabhängigkeiten, Infrastruktur und Secrets. HIGH/CRITICAL blockieren, auch ohne verfügbare Korrektur. Keine neuen Ausnahmen oder Baselines.
- Semgrep OSS: `p/security-audit`, `p/github-actions` und `p/dockerfile`; jeder Fund und Analysefehler blockiert. Regeln werden zur Laufzeit heruntergeladen; der Scanner ist per Digest festgelegt. Metriken sind deaktiviert. Vendor- und node_modules-Verzeichnisse sind für SAST und Trivy ausgenommen; ihre Lockfiles außerhalb dieser Verzeichnisse werden geprüft.
- Ein abschließender Gate-Job schlägt auch bei abgebrochenen oder übersprungenen Prüfungen fehl. Bestehende Anwendungstests bleiben erforderlich.

Quellcode und Rohreports werden nicht an einen Scandienst gesendet oder als Artefakte veröffentlicht. Ausgaben enthalten nur Kennung, Pfad und Position/Schweregrad; keine Quellausschnitte oder Secret-Werte. Die Scanner laden Images, Regeln und Schwachstellendatenbanken herunter. Es werden keine Paketlisten an einen Auditdienst geschickt. Bereits bestehende Audit-Workflows behalten ihr bisheriges Verhalten.

## Grenzen und Aktivierung

Nach Review und Merge die neuen Checks in GitHub als verpflichtend für die Integrationsbranches festlegen; außerdem Änderungen an `.github/` durch unabhängige Reviewer schützen, Umgehungen einschränken und Production-Environments schützen. Diese Repository-Einstellungen werden durch einen Datei-PR nicht aktiviert. Die genaue Check-Bezeichnung dem ersten CI-Lauf entnehmen (Job „Security gate“). PRs aus Forks benötigen eventuell die GitHub-Freigabe. Geplante Workflows starten erst nach Merge in den Standardbranch und können von GitHub bei Inaktivität deaktiviert werden.

Die Scans ersetzen keine Prüfung von Zugriffskontrolle, Geschäftslogik, WordPress-/Host-Patches, extern eingebundenen CDN-Skripten oder externen Ports. Semgrep OSS hat sprach- und regelabhängige Grenzen; insbesondere ist Monkey C nicht abgedeckt. Fehlende Lockfiles bedeuten fehlende oder unvollständige Versionsprüfung; ein grüner Scan bestätigt keine vollständige Abdeckung. Abhängigkeiten aktualisieren und Fehlalarme nur nach konkretem Review behandeln; niemals pauschal Fehler ignorieren.

## Inventar dieser Änderung

Erkannte eigene Lockfiles bzw. Python-Abhängigkeitslisten:

- Keine; keine vollständige versionsbezogene Abhängigkeitsprüfung möglich.

Manifeste ohne benachbartes erkanntes Lockfile:

- `composer.json`
- `library/Zend/Authentication/composer.json`
- `library/Zend/Barcode/composer.json`
- `library/Zend/Cache/composer.json`
- `library/Zend/Captcha/composer.json`
- `library/Zend/Code/composer.json`
- `library/Zend/Config/composer.json`
- `library/Zend/Console/composer.json`
- `library/Zend/Crypt/composer.json`
- `library/Zend/Db/composer.json`
- `library/Zend/Debug/composer.json`
- `library/Zend/Di/composer.json`
- `library/Zend/Dom/composer.json`
- `library/Zend/Escaper/composer.json`
- `library/Zend/EventManager/composer.json`
- `library/Zend/Feed/composer.json`
- `library/Zend/File/composer.json`
- `library/Zend/Filter/composer.json`
- `library/Zend/Form/composer.json`
- `library/Zend/Http/composer.json`
- `library/Zend/I18n/composer.json`
- `library/Zend/InputFilter/composer.json`
- `library/Zend/Json/composer.json`
- `library/Zend/Ldap/composer.json`
- `library/Zend/Loader/composer.json`
- `library/Zend/Log/composer.json`
- `library/Zend/Mail/composer.json`
- `library/Zend/Math/composer.json`
- `library/Zend/Memory/composer.json`
- `library/Zend/Mime/composer.json`
- `library/Zend/ModuleManager/composer.json`
- `library/Zend/Mvc/composer.json`
- `library/Zend/Navigation/composer.json`
- `library/Zend/Paginator/composer.json`
- `library/Zend/Permissions/Acl/composer.json`
- `library/Zend/Permissions/Rbac/composer.json`
- `library/Zend/ProgressBar/composer.json`
- `library/Zend/Serializer/composer.json`
- `library/Zend/Server/composer.json`
- `library/Zend/ServiceManager/composer.json`
- `library/Zend/Session/composer.json`
- `library/Zend/Soap/composer.json`
- `library/Zend/Stdlib/composer.json`
- `library/Zend/Tag/composer.json`
- `library/Zend/Test/composer.json`
- `library/Zend/Text/composer.json`
- `library/Zend/Uri/composer.json`
- `library/Zend/Validator/composer.json`
- `library/Zend/Version/composer.json`
- `library/Zend/View/composer.json`
- `library/Zend/XmlRpc/composer.json`
- `resources/composer.json`

Lokaler Gate-Test: `python3 -m unittest discover -s .github/security -p "test_*.py" -v`. Scanner mit Docker: `python3 .github/security/scan.py gitleaks` (entsprechend `trivy` oder `semgrep`). Bei Scannerfehlern lokal reproduzieren; Rohdiagnosen können vertrauliche Daten enthalten und werden daher nicht veröffentlicht.
