id:: 6b29b8cf-6713-4113-a80e-e78c56002880

- ## Preface
  - [Agent Skills Best Practices—Patterns for effective instructions](https://agentskills.io/skill-creation/best-practices#patterns-for-effective-instructions)
- ## Gotchas Sections
  - The highest-value content in many skills is a list of gotchas — environment-specific facts that defy reasonable assumptions. These aren’t general advice (“handle errors appropriately”) but concrete corrections to mistakes the agent will make without being told otherwise:
    - ```
      ## Gotchas
      
      - The `users` table uses soft deletes. Queries must include
        `WHERE deleted_at IS NULL` or results will include deactivated accounts.
      - The user ID is `user_id` in the database, `uid` in the auth service,
        and `accountId` in the billing API. All three refer to the same value.
      - The `/health` endpoint returns 200 as long as the web server is running,
        even if the database connection is down. Use `/ready` to check full
        service health.
      ```
  - Keep gotchas in `SKILL.md` where the agent reads them before encountering the situation. A separate reference file works if you tell the agent when to load it, but for non-obvious issues, the agent may not recognize the trigger.
  - **Note**: When an agent makes a mistake you have to correct, add the correction to the gotchas section. This is one of the most direct ways to improve a skill iteratively (see Refine with real execution).
  - For a more structured approach to iteration, including test cases, assertions, and grading, see Evaluating skill output quality.
- ## Templates for Output Format
  - When you need the agent to produce output in a specific format, provide a template. This is more reliable than describing the format in prose, because agents pattern-match well against concrete structures. Short templates can live inline in `SKILL.md`; for longer templates, or templates only needed in certain cases, store them in `assets/` and reference them from `SKILL.md` so they only load when needed.
    - ````
      ## Report structure
      
      Use this template, adapting sections as needed for the specific analysis:
      
      ```markdown
      # [Analysis Title]
      
      ## Executive summary
      [One-paragraph overview of key findings]
      
      ## Key findings
      - Finding 1 with supporting data
      - Finding 2 with supporting data
      
      ## Recommendations
      1. Specific actionable recommendation
      2. Specific actionable recommendation
      ```
      ````
    -
- ## Checklists for Multi-step Workflows
  - An explicit checklist helps the agent track progress and avoid skipping steps, especially when steps have dependencies or validation gates.
    - ```
      ## Form processing workflow
      
      Progress:
      - [ ] Step 1: Analyze the form (run `scripts/analyze_form.py`)
      - [ ] Step 2: Create field mapping (edit `fields.json`)
      - [ ] Step 3: Validate mapping (run `scripts/validate_fields.py`)
      - [ ] Step 4: Fill the form (run `scripts/fill_form.py`)
      - [ ] Step 5: Verify output (run `scripts/verify_output.py`)
      ```
- ## Validation Loops
  - Instruct the agent to validate its own work before moving on. The pattern is: do the work, run a validator (a script, a reference checklist, or a self-check), fix any issues, and repeat until validation passes.
    - ```
      ## Editing workflow
      
      1. Make your edits
      2. Run validation: `python scripts/validate.py output/`
      3. If validation fails:
         - Review the error message
         - Fix the issues
         - Run validation again
      4. Only proceed when validation passes
      ```
  - A reference document can also serve as the “validator” — instruct the agent to check its work against the reference before finalizing.
- ## Plan-Validate-Execute
  - For batch or destructive operations, have the agent create an intermediate plan in a structured format, validate it against a source of truth, and only then execute.
    - ```
      ## PDF form filling
      
      1. Extract form fields:
         `python scripts/analyze_form.py input.pdf` → `form_fields.json`
         (lists every field name, type, and whether it's required)
      
      2. Create `field_values.json` mapping each field name to its intended value
      
      3. Validate:
         `python scripts/validate_fields.py form_fields.json field_values.json`
         (checks that every field name exists in the form, types are compatible, and
         required fields aren't missing)
      
      4. If validation fails, revise `field_values.json` and re-validate
      
      5. Fill the form:
         `python scripts/fill_form.py input.pdf field_values.json output.pdf`
      ```
  - The key ingredient is step 3: a validation script that checks the plan (`field_values.json`) against the source of truth (`form_fields.json`). Errors like “Field ‘signature_date’ not found — available fields: customer_name, order_total, signature_date_signed” give the agent enough information to self-correct.
- ## Bundling Reusable Scripts
  - When iterating on a skill, compare the agent’s execution traces across test cases. If you notice the agent independently reinventing the same logic each run — building charts, parsing a specific format, validating output — that’s a signal to write a tested script once and bundle it in `scripts/`.
  - For more on designing and bundling scripts, see Using scripts in skills.
- ## Next Steps
  - Once you have a working skill, two guides can help you refine it further:
    - Evaluating skill output quality — Set up test cases, grade results, and iterate systematically.
    - Optimizing skill descriptions — Test and improve your skill’s `description` field so it triggers on the right prompts.