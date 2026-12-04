<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- Never show simulated or hardcoded prediction numbers; KPIs, charts and history stay empty until the user's trained Python model is connected (user requirement).
- The UI↔model contract lives in src/lib/model.ts (MODEL_FEATURES mirrors the notebook's `features` list); keep it in sync with the trained pipeline.
- The trained RandomForest is exported to JSON (model_api/train_and_export.py) and run in the browser by src/lib/rf-predictor.ts, since the app can't run Python; inputs are float32-cast to match sklearn exactly. Retrain → re-export → re-upload the asset src/data/rf_model.json.asset.json.
- Predictions persist in public.predictions (features/planning/result jsonb, user_id default auth.uid()); RLS lets each signed-in staff member see/add only their own rows, nobody edits/deletes. App pages live under src/routes/_authenticated/ (client-only getUser gate); /auth is sign-in (email, Google, Lovable).
