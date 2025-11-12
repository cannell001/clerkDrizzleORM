# Supabase Migration Notes

This project is currently wired up for Neon via the HTTP driver. Below are the steps seen in the terminal session for switching to a self-hosted Supabase PostgreSQL instance.

1. Replace the Neon-specific import in `database/drizzle.ts` with `drizzle-orm/node-postgres` and initialize a `pg` `Pool`.
2. Remove `@neondatabase/serverless` from `package.json` dependencies and add `pg` (plus `@types/pg` if needed).
3. Keep `drizzle.config.ts` pointing at `.env.local`, but update `DATABASE_URL` in that file to use the Supabase connection string (include `sslmode=require` or configure the pool’s `ssl` option).
4. Ensure any code that uses `db` (e.g., `lib/actions/user.action.ts`) runs on the Node runtime instead of the edge, since the node-postgres pool won’t work in edge/serverless environments.
5. After updating the connection, run `npm run db:generate` and `npm run db:migrate` to confirm Drizzle connects successfully.
/***************Original On Screen---
Once those steps are complete, the app should target the Supabase Postgres database instead of Neon.

Explored
  └ List ls                                                                              
    Search Neon                                                                          
    List database                                                                        
    Read drizzle.config.ts, drizzle.ts                                                   
    Search neon                                                                          
    Search from \"@/database/drizzle                                                     
    Read user.action.ts, package.json                                                    
                                                                                         
• I'll outline detailed instructions for replacing the Neon driver with pg for a Next.js 
  15 environment, including setting up the drizzle-orm/node-postgres integration,        
  configuring environment variables like DATABASE_URL and SSL options for Supabase,      
  updating relevant files like database/drizzle.ts, and ensuring dependencies are        
  adjusted accordingly. I'll also cover verifying the setup and build process to help the



• Explored
  └ Read schema.ts

• I'll organize clear step-by-step instructions for switching from Neon to a self-     
  hosted Supabase Postgres, including dependency changes, config updates, and verifying
  environment variables and migrations, referencing key file lines like database/      
  drizzle.ts and package.json.                                                         

─ Worked for 54s ──────────────────────────────────────────────────────────────────────

• Refactor Steps

  - Swap out the Neon-specific driver in database/drizzle.ts:1-7. Replace drizzle-     
    orm/neon-http plus @neondatabase/serverless with drizzle-orm/node-postgres
    and a pg Pool, e.g. initialize const pool = new Pool({ connectionString:           
    process.env.DATABASE_URL, ssl: process.env.NODE_ENV === 'production' ?             
    { rejectUnauthorized: false } : false }); and export drizzle(pool). This gives you 
    a standard Postgres client that works with Supabase’s self-hosted instance.        
  - Update dependencies in package.json:1-25 (and lockfile) by removing @neondatabase/ 
    serverless and adding pg (and optionally @types/pg if you want stronger typing).   
    Run npm install pg so Drizzle can talk to Supabase via node-postgres.              
  - Point DATABASE_URL in .env.local to the Supabase connection string you get         
    string includes ?sslmode=require (or configure the Pool’s ssl option as above).    
    drizzle.config.ts:1-11 already reads .env.local, so Drizzle Kit migrations will    
    reuse the new connection automatically.
  - If you previously relied on Neon’s HTTP driver for edge compatibility, double-check
    db:migrate, or a small test query to Supabase. Commit the dependency changes and   


• Added docs/supabase.md (+11 -0)
     1 +# Supabase Migration Notes
     2 +
     3 +This project is currently wired up for Neon via the HTTP driver. Below are the 
        steps seen in the terminal session for switching to a self-hosted Supabase Post
        greSQL instance.
     4 +
     5 +1. Replace the Neon-specific import in `database/drizzle.ts` with `drizzle-orm/
        node-postgres` and initialize a `pg` `Pool`.
     6 +2. Remove `@neondatabase/serverless` from `package.json` dependencies and add `
        pg` (plus `@types/pg` if needed).
     7 +3. Keep `drizzle.config.ts` pointing at `.env.local`, but update `DATABASE_URL`
         in that file to use the Supabase connection string (include `sslmode=require` 
        or configure the pool’s `ssl` option).                                         
     8 +4. Ensure any code that uses `db` (e.g., `lib/actions/user.action.ts`) runs on 
        n edge/serverless environments.
    10 +
    11 +Once those steps are complete, the app should target the Supabase Postgres data
    11 +Once those steps are complete, the app should target the Supabase Postgres data
        base instead of Neon.

─ Worked for 9s ───────────────────────────────────────────────────────────────────────
─ Worked for 9s ───────────────────────────────────────────────────────────────────────

• Wrote the migration notes into docs/supabase.md:1 so you have the Neon→Supabase      

