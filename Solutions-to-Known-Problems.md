**Authors:**   

 Csrthom044 - Rachel Thomas - [rthom044@odu.edu](mailto:rthom044@odu.edu)    
 RetroNuva10 - Benjamin Keckley - [bkeck003@odu.edu](mailto:bkeck003@odu.edu)  

---

## Liquibase Checksum / Validation Errors
Symptoms: Backend crashes on startup with ValidationFailedException or checksum mismatches after pulling updates from git or editing custom parameters.
Resolution: Clear your local liquibase history log constraints and re-initialize the schemas.

* Mac/Linux: ./gradlew liquibaseDropAll liquibaseClearChecksums followed by ./gradlew
* Windows: .\gradlew liquibaseDropAll liquibaseClearChecksums followed by .\gradlew

## Foreign-Key Constraint Failures Natively During Database Seed
Symptoms: java.sql.SQLIntegrityConstraintViolationException during the application initialization process.
Resolution: This happens if your team-maintained CSV entries point to missing data relations.

   1. Inspect the crashing entity name provided in your terminal stack trace logs.
   2. Locate the corresponding source file inside src/main/resources/config/liquibase/fake-data/.
   3. Verify that all values assigned to relationship tracking fields (e.g., question_id, next_stage_id) map directly to an id that actually exists in the related CSV file.

## Delimiter & Parsing Broken Rows
Symptoms: Text contains structural cutoffs, fields leak across multiple columns, or data columns mismatch.
Resolution: Ensure commas (,) have not been added as columns delimiters.

   1. Open the broken .csv file with a plain-text engine (e.g., VS Code, Vim, Notepad).
   2. Check that the first declaration index uses a semicolon (;) separator.
   3. Verify that text columns containing internal punctuation symbols are securely enclosed with quote characters ("...").

## Seeded Authentication Issues or Login Failures
Symptoms: Accessing the application at http://localhost:9000 prompts credential rejections for rthomas or mablegirl.
Resolution: Local database storage configurations can become stale after migrations.

   1. Run a database teardown with ./gradlew liquibaseDropAll.
   2. Boot the platform fresh using ./gradlew to correctly re-seed the context parameters.
   3. Confirm that your entry references match the user profile settings (user_profile_id = 1 for Rachel, user_profile_id = 2 for Chewie).

## JHipster Overwrote KIP Domain Records with Fake Mock Data
Symptoms: Human-readable text strings disappear and get replaced by randomized alphanumeric placeholder texts or lorem-ipsum generation blocks.
Resolution: JHipster defaults to overwrite configuration items if flags are dropped.

   1. Discard modified tracking items via git checkout: git checkout -- src/main/resources/config/liquibase/fake-data/
   2. Next time you migrate rules, ensure you append the explicit bypass parameters:
   bash jhipster import-jdl jhipster-jdl.jdl --force --skip-fake-data 