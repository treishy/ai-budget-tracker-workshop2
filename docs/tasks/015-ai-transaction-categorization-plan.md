# Plan: AI Transaction Categorization (from step 015 planning)

This file captures the planning outcome for adding AI-based category suggestions to the transaction enhancement flow.

## Contract (inputs / outputs)

- Inputs:
  - CSV import rows (Date, Description, Amount, Balance)
  - Account name and user id
- AI input to GPT mini:
  - A list of distinct raw descriptions (optionally include amount and account context)
- AI output (JSON array):
  - originalDescription: string
  - enhancedDescription: string
  - suggestedCategory: string | null (use fixed taxonomy or "Other")
  - confidenceScore: number (0..1)

## High-level changes

1. GPT mini / prompt changes
   - Expand system prompt to request `suggestedCategory` and provide a category taxonomy.
   - Provide examples mapping messy description to enhancedDescription + suggestedCategory + confidence.
   - Enforce JSON-array-only output (or fenced ```json block) and conservative confidence scoring.
   - Optionally include transaction amount and account in the user prompt to improve categorization.

2. Enhancer server-side changes
   - Add `SuggestedCategory` to `EnhancedTransactionDescription` in the enhancer implementation.
   - Update `CreateSystemPrompt()` and `CreateUserPrompt()` in `TransactionEnhancer.cs`.
   - Parse and deserialize `SuggestedCategory` in `ParseEnhancedDescriptions()`.
   - Map enhancements back to transactions using normalized originalDescription -> enhancement lookup.
   - Optionally add `CategoryConfidence` to the `Transaction` model (EF migration required) if persistence of confidence is desired.

3. Import & enhancement logic updates
   - When importing, set `transaction.Category = enhancement.SuggestedCategory` when present.
   - Update `ProcessEnhancementsAsync()` to return `TransactionEnhancementResult` items that include `SuggestedCategory`.
   - Update `EnhanceImportAsync()` to apply both `Description` and `Category` when user applies enhancements and confidence >= threshold.

4. Types / DTOs
   - Add `SuggestedCategory` to `TransactionEnhancementResult` in `ImportResult.cs`.
   - Update the frontend TypeScript `TransactionEnhancement` type.

5. Frontend
   - Add `suggestedCategory` to `src/BudgetTracker.Web/src/features/transactions/types.ts`.
   - Update `FileUpload.tsx` enhancement preview to show category badges and confidence.

6. Tests
   - Unit tests for `ParseEnhancedDescriptions` (valid JSON and invalid JSON fallback).
   - Integration tests for `/api/transactions/import` and `/api/transactions/import/enhance` to verify SuggestedCategory flows through preview and apply steps.

## Files to change (PR-sized breakdown)

PR 1 — Core backend (recommended first)
- Edit: `src/BudgetTracker.Api/Features/Transactions/Import/Enhancement/TransactionEnhancer.cs`
  - Add `SuggestedCategory` to `EnhancedTransactionDescription`.
  - Update `CreateSystemPrompt()` and `CreateUserPrompt()` to request categories and include examples.
  - Tolerant parsing of suggestedCategory in `ParseEnhancedDescriptions()`.
- Edit: `src/BudgetTracker.Api/Features/Transactions/Import/ImportResult.cs`
  - Add `public string? SuggestedCategory { get; set; }` to `TransactionEnhancementResult`.
- Edit: `src/BudgetTracker.Api/Features/Transactions/Import/ImportApi.cs`
  - Map `SuggestedCategory` to `transaction.Category` during import and enhancement application.
  - Change `ProcessEnhancementsAsync()` to map by originalDescription lookup and fill SuggestedCategory in `TransactionEnhancementResult`.
- Add Unit tests for the enhancer parsing.

PR 2 — Frontend
- Edit: `src/BudgetTracker.Web/src/features/transactions/types.ts`
  - Add `suggestedCategory?: string` to `TransactionEnhancement`.
- Edit: `src/BudgetTracker.Web/src/features/transactions/components/FileUpload.tsx`
  - Show category badges in the enhancement preview (UI snippet exists in docs).
- Run frontend build and fix any ensuing TS issues.

PR 3 — Optional persistence and telemetry
- Edit: `src/BudgetTracker.Api/Features/Transactions/TransactionTypes.cs`
  - Add `public decimal? CategoryConfidence { get; set; }` and update DTOs.
- Create EF Migration and update database.
- Update backend apply logic to store `CategoryConfidence`.
- Add UI display of category confidence in transaction details.

## Prompt recommendation (system + user)

- System prompt should:
  - Provide a strict taxonomy list (Shopping, Groceries, Food & Drink, Entertainment, Gas & Fuel, Utilities, Transportation, Healthcare, Transfer, Cash & ATM, Technology, Subscriptions, Travel, Education, Other)
  - Provide examples mapping messy descriptions to enhancedDescription + category + confidence
  - Require JSON only output and conservative confidences. Example rule: "If unsure, use 'Other' and confidence <= 0.3".

- User prompt should send a JSON array of descriptions (and optionally amount) and ask for a JSON array response.

### Example expected model output (for tests)
```json
[
  {
    "originalDescription": "AMZN MKTP US*123456789",
    "enhancedDescription": "Amazon Marketplace Purchase",
    "suggestedCategory": "Shopping",
    "confidenceScore": 0.92
  }
]
```

## Matching strategy
- Enhancer will be called with distinct descriptions to reduce cost.
- Build a dictionary from normalized originalDescription -> enhancement.
- For each transaction row, lookup normalized description and apply the enhancement (this covers duplicates).
- Normalization: Trim, lower-case, collapse whitespace.

## Edge cases
- AI returns fewer results than requested: fall back to original description and confidence 0.0.
- AI invents categories outside taxonomy: map to "Other" or sanitize to the taxonomy before applying.
- Low confidence: show in preview but do not auto-apply unless user confirms or confidence >= threshold.

## Tests to add
- Unit: `TransactionEnhancer_ParseEnhancedDescriptions_ShouldHandleExpectedJson`
- Unit: `TransactionEnhancer_ParseEnhancedDescriptions_FallsBackOnInvalidJson`
- Integration: `ImportApi_ImportWithEnhancements_ShouldReturnEnhancementsWithSuggestedCategory`
- Integration: `EnhanceImportAsync_ApplyEnhancements_ShouldUpdateTransactionCategoryWhenConfidenceHigh`

## Estimated effort
- Backend core changes: 2–4 hours
- Frontend UI + types: 1–2 hours
- Optional persistence + migration: 1–2 hours

## Deployment notes
- `Transaction.Category` already exists so no immediate DB changes needed.
- If adding `CategoryConfidence`, an EF migration will be required during deployment.

---

If you'd like I can implement PR 1 now (backend changes + unit tests) and run the solution build and tests. Please confirm and I'll proceed.