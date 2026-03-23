# SURGICAL.AI — Content Plan Module Build Prompt
## For Claude Code — Complete Build Specification

---

## CONTEXT

You are building a module for Surgical.AI, a Romanian SaaS tool that measures and improves how visible local businesses are when people ask AI chatbots (ChatGPT, Gemini, Perplexity, Claude) for recommendations.

### How the system works:
1. **Analysis phase (already built):** An n8n workflow generates 50 queries relevant to a business (e.g., "restaurant italian Brașov" for a restaurant called Prato), tests each query against ChatGPT with web search enabled, and stores results in Supabase. Each query result includes: mentioned (yes/no), position (#1, #2, #3), sentiment (Pozitiv/Neutru/Negativ), competitors mentioned, and the full LLM response with cited sources.

2. **Content Plan phase (THIS MODULE — what you're building):** Takes the 50 query results, identifies all failed/weak queries, and generates a 30-day blog content calendar. Each blog post is strategically written to make the business appear in AI responses for the failed queries.

3. **Re-test phase:** After 30 days, the same 50 queries are tested again. The score should improve because the new content now gets found by ChatGPT's web search (RAG system).

### The critical insight about RAG vs training data:
LLMs answer simple queries ("restaurant italian Brașov") from training data — you can't influence that. But when the query is specific or complex enough, the LLM activates web search (RAG) and pulls from fresh, indexed content. Our content strategy exploits this by:
- Targeting the SAME failed query keywords
- But writing content that is so specific, unique, and fresh that it lives in RAG territory
- Including freshness signals (year, month, seasonal references) that make the content get picked up by web search
- Answering complex sub-questions that force the LLM to search the web

Example:
```
Failed query: "restaurant italian Brașov"

BAD content: "Prato — Restaurant Italian în Brașov" 
  → Generic, competes with training data, loses

GOOD content: "7 Semne Că Ești într-un Restaurant Italian Autentic — Cum Le Bifează Prato în Brașov"
  → Unique angle, specific, still contains "restaurant italian" + "Brașov"
  → Too specific for training data → forces web search → gets cited
```

### Tech stack:
- **Backend workflows:** n8n (self-hosted)
- **Database:** Supabase (PostgreSQL + Auth + RLS)
- **Frontend:** Lovable (React + Tailwind + Supabase client)
- **AI:** OpenAI API (GPT-4o) for content generation, called from n8n via HTTP Request nodes
- **Existing Supabase tables:** businesses, test_runs, query_results (from analysis phase)

---

## WHAT TO BUILD

### Part 1: Supabase Schema (new tables)

Create these tables in the existing Supabase project:

```sql
-- ============================================
-- TABLE: content_plans
-- One plan per test run per business
-- ============================================
CREATE TABLE content_plans (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
  test_run_id UUID REFERENCES test_runs(id) ON DELETE CASCADE,
  
  -- Strategy distribution
  total_posts INTEGER DEFAULT 30,
  captura_count INTEGER DEFAULT 0,
  ascensiune_count INTEGER DEFAULT 0,
  sentiment_count INTEGER DEFAULT 0,
  competitie_count INTEGER DEFAULT 0,
  supporting_count INTEGER DEFAULT 0,
  
  -- Current scores (snapshot from analysis)
  current_score INTEGER,
  current_mention_rate DECIMAL(5,2),
  current_avg_position DECIMAL(3,1),
  current_sentiment_rate DECIMAL(5,2),
  
  -- Estimated scores after implementation
  estimated_score INTEGER,
  estimated_mention_rate DECIMAL(5,2),
  estimated_avg_position DECIMAL(3,1),
  estimated_sentiment_rate DECIMAL(5,2),
  
  -- Status tracking
  status TEXT DEFAULT 'generating' CHECK (status IN ('generating', 'ready', 'in_progress', 'completed', 'failed')),
  posts_published INTEGER DEFAULT 0,
  
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- ============================================
-- TABLE: content_pieces
-- The actual generated blog posts, FAQ pages, etc.
-- ============================================
CREATE TABLE content_pieces (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  plan_id UUID REFERENCES content_plans(id) ON DELETE CASCADE,
  business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
  
  -- Calendar position
  day_number INTEGER CHECK (day_number >= 1 AND day_number <= 30),
  publish_date DATE,
  
  -- Strategy and type
  strategy TEXT CHECK (strategy IN ('captura', 'ascensiune', 'sentiment', 'competitie', 'supporting', 'reinforcement')),
  content_type TEXT CHECK (content_type IN ('pillar', 'product_deep', 'faq_page', 'local_context', 'listicle', 'reputation', 'differentiation', 'process_bts', 'guide', 'seasonal', 'comparison', 'event_hook', 'reinforcement')),
  priority TEXT CHECK (priority IN ('CRITICĂ', 'RIDICATĂ', 'MEDIE')),
  
  -- Article content
  title TEXT NOT NULL,
  slug TEXT,
  meta_description TEXT,
  answer_capsule TEXT,
  body_html TEXT,
  body_text TEXT,
  
  -- Schema markup
  schema_json JSONB,
  
  -- Metrics
  word_count INTEGER,
  ai_citation_score INTEGER CHECK (ai_citation_score >= 0 AND ai_citation_score <= 100),
  score_breakdown JSONB,
  
  -- Targeting
  target_query_ids UUID[],
  target_queries_text TEXT[],
  key_phrases TEXT[],
  unique_angle TEXT,
  pillar TEXT CHECK (pillar IN ('identitate', 'specialitati', 'reputatie', 'local', 'autoritate')),
  
  -- Client actions
  status TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'approved', 'published', 'skipped')),
  published_url TEXT,
  published_at TIMESTAMPTZ,
  
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- ============================================
-- TABLE: query_content_map
-- Maps which content piece targets which query
-- Enables before/after comparison on re-test
-- ============================================
CREATE TABLE query_content_map (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  query_result_id UUID REFERENCES query_results(id) ON DELETE CASCADE,
  content_piece_id UUID REFERENCES content_pieces(id) ON DELETE CASCADE,
  strategy TEXT,
  
  -- Before (from original test)
  pre_mentioned BOOLEAN,
  pre_position INTEGER,
  pre_sentiment TEXT,
  
  -- After (filled on re-test)
  post_mentioned BOOLEAN,
  post_position INTEGER,
  post_sentiment TEXT,
  
  created_at TIMESTAMPTZ DEFAULT now()
);

-- ============================================
-- INDEXES
-- ============================================
CREATE INDEX idx_content_plans_business ON content_plans(business_id);
CREATE INDEX idx_content_plans_test_run ON content_plans(test_run_id);
CREATE INDEX idx_content_pieces_plan ON content_pieces(plan_id);
CREATE INDEX idx_content_pieces_day ON content_pieces(plan_id, day_number);
CREATE INDEX idx_query_content_map_query ON query_content_map(query_result_id);
CREATE INDEX idx_query_content_map_content ON query_content_map(content_piece_id);

-- ============================================
-- ROW LEVEL SECURITY
-- ============================================
ALTER TABLE content_plans ENABLE ROW LEVEL SECURITY;
ALTER TABLE content_pieces ENABLE ROW LEVEL SECURITY;
ALTER TABLE query_content_map ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users see own content plans" ON content_plans
  FOR ALL USING (business_id IN (
    SELECT id FROM businesses WHERE user_id = auth.uid()
  ));

CREATE POLICY "Users see own content pieces" ON content_pieces
  FOR ALL USING (business_id IN (
    SELECT id FROM businesses WHERE user_id = auth.uid()
  ));

CREATE POLICY "Users see own query content map" ON query_content_map
  FOR ALL USING (query_result_id IN (
    SELECT id FROM query_results WHERE test_run_id IN (
      SELECT id FROM test_runs WHERE business_id IN (
        SELECT id FROM businesses WHERE user_id = auth.uid()
      )
    )
  ));
```

---

### Part 2: n8n Workflow — "Surgical — Content Plan Generator"

Build this as an n8n workflow that can be imported. The workflow is triggered via webhook from the Lovable dashboard.

#### Node-by-node specification:

**Node 1: Webhook — Primire Cerere Plan Conținut**
```
Type: Webhook
Method: POST
Path: /generate-content-plan
Authentication: Header Auth (match with Supabase service key)
Expected body:
{
  "business_id": "uuid",
  "test_run_id": "uuid"
}
Response: Immediate 202 Accepted (async processing)
```

**Node 2: Supabase — Get Business Info**
```
Type: Supabase
Operation: Get
Table: businesses
Filter: id = {{$json.business_id}}
Returns: name, city, branch, description, address, specialties, unique_selling_points
```

**Node 3: Supabase — Get All Query Results**
```
Type: Supabase
Operation: Get Many
Table: query_results
Filter: test_run_id = {{$json.test_run_id}}
Returns: all 50 query results with mentioned, position, sentiment, competitors, llm_response
```

**Node 4: Code — Categorize Queries into Strategies**
```javascript
// Input: all 50 query results + business info
const queries = $input.all();
const results = {
  captura: [],       // not mentioned at all
  ascensiune: [],    // mentioned but position > 1
  sentiment: [],     // mentioned but sentiment != Pozitiv
  competitie: [],    // competitor at better position
  all_failed_texts: [],  // just the query texts for failed ones
  stats: {}
};

for (const item of queries) {
  const q = item.json;
  
  if (!q.mentioned) {
    results.captura.push(q);
    results.all_failed_texts.push(q.query_text);
  } else {
    if (q.position && q.position > 1) {
      results.ascensiune.push(q);
    }
    if (q.sentiment && q.sentiment !== 'Pozitiv') {
      results.sentiment.push(q);
    }
    if (q.competitors && q.competitors.length > 0 && q.position > 1) {
      results.competitie.push(q);
    }
  }
}

// Determine content distribution strategy
const failedCount = results.captura.length;
let distribution;
if (failedCount > 35) {
  distribution = 'heavy_captura'; // 70% captura
} else if (failedCount > 20) {
  distribution = 'balanced';      // 40% captura
} else {
  distribution = 'refinement';    // 20% captura
}

results.stats = {
  total_queries: queries.length,
  total_failed: results.captura.length,
  total_low_position: results.ascensiune.length,
  total_bad_sentiment: results.sentiment.length,
  total_competition: results.competitie.length,
  distribution: distribution
};

return [{ json: results }];
```

**Node 5: Supabase — Create Content Plan Record**
```
Type: Supabase
Operation: Insert
Table: content_plans
Data: {
  business_id: from webhook,
  test_run_id: from webhook,
  captura_count: from stats,
  ascensiune_count: from stats,
  sentiment_count: from stats,
  competitie_count: from stats,
  current_score: (fetch from test_runs table),
  current_mention_rate: calculated,
  current_avg_position: calculated,
  current_sentiment_rate: calculated,
  status: 'generating'
}
Returns: plan_id (needed for content_pieces)
```

**Node 6: AI — Cluster Queries and Generate 30-Day Calendar**

This is the most important AI call. It takes all the categorized queries and creates the full 30-day plan with unique angles.

```
Type: HTTP Request
Method: POST
URL: https://api.openai.com/v1/chat/completions
Headers: Authorization: Bearer {{$credentials.openai_api_key}}

Body:
{
  "model": "gpt-4o",
  "temperature": 0.7,
  "max_tokens": 8000,
  "messages": [
    {
      "role": "system",
      "content": "You are a content strategist for Surgical.AI, specializing in creating blog content that makes Romanian local businesses visible in AI chatbot responses.\n\nYour content strategy is based on a critical understanding of how LLMs work:\n- Simple queries ('restaurant italian Brașov') are answered from training data — generic content won't help.\n- Specific/complex queries trigger web search (RAG) — fresh, unique content gets cited.\n- Therefore, every blog post must TARGET the failed query keywords but be WRITTEN with a unique, specific angle that forces LLMs to use web search to find it.\n\nContent rules:\n1. Every post must contain the target query keywords naturally — this is non-negotiable\n2. Every post must have a unique angle that doesn't exist in any LLM's training data\n3. Every post must include freshness signals: current year (2026), month, 'actualizat', seasonal references\n4. Every post must provide genuinely unique information: specific processes, exact numbers, behind-the-scenes details, comparisons, educational content\n5. Write in natural, engaging Romanian — not keyword-stuffed SEO copy\n6. Every post title should be compelling and contain target keywords naturally\n\nUnique angle types to use:\n- Process/How-we-do-it: 'Cum preparăm X — procesul pas cu pas'\n- Comparison/Education: 'X vs Y — diferențe și de ce contează'\n- Behind-the-scenes: 'O zi în bucătăria/atelierul/cabinetul nostru'\n- Specific numbers: exact temperatures, measurements, timing, prices\n- Supply chain story: where ingredients/materials come from\n- Customer scenarios: 'Pentru aniversare / grup / copii / vegani / buget redus'\n- Seasonal/Dated: current month menus, seasonal specials, year-specific content\n- Myth-busting: '3 greșeli despre X pe care le fac toți'\n- Staff expertise: personal stories, qualifications, experience\n- Listicle with depth: 'Top 5 X — cu explicații detaliate'\n- Long-tail Q&A: hyper-specific questions only your business can answer"
    },
    {
      "role": "user",
      "content": "Create a 30-day content calendar for this business.\n\nBUSINESS INFO:\nName: {{business_name}}\nType: {{branch}}\nCity: {{city}}\nAddress: {{address}}\nDescription: {{description}}\nSpecialties: {{specialties}}\nUnique Selling Points: {{unique_selling_points}}\n\nFAILED QUERIES (not mentioned by AI — these are the PRIMARY targets):\n{{captura_queries_list}}\n\nLOW POSITION QUERIES (mentioned but not #1 — SECONDARY targets):\n{{ascensiune_queries_list_with_positions_and_competitors}}\n\nBAD SENTIMENT QUERIES (mentioned but neutral/negative — TERTIARY targets):\n{{sentiment_queries_list_with_current_sentiment}}\n\nDISTRIBUTION STRATEGY: {{distribution}}\n\nINSTRUCTIONS:\n1. Create exactly 30 blog posts, one per day\n2. Each post must target 2-4 failed queries (by containing their keywords naturally)\n3. Each post must have a UNIQUE ANGLE — never generic titles\n4. Week 1 (days 1-7): Focus on CAPTURĂ — highest priority failed queries. Day 4 should be a comprehensive FAQ page.\n5. Week 2 (days 8-14): Mix CAPTURĂ with ASCENSIUNE\n6. Week 3 (days 15-21): Mix ASCENSIUNE with SENTIMENT\n7. Week 4 (days 22-28): COMPETIȚIE + reinforcement + seasonal\n8. Days 29-30: Comprehensive summary posts that re-cover top queries\n9. Include freshness signals in every title where natural\n10. Assign each post a pillar: identitate / specialitati / reputatie / local / autoritate\n11. Assign each post a strategy: captura / ascensiune / sentiment / competitie / supporting / reinforcement\n12. Assign each post a priority: CRITICĂ / RIDICATĂ / MEDIE\n13. Assign each post a content_type: pillar / product_deep / faq_page / local_context / listicle / reputation / differentiation / process_bts / guide / seasonal / comparison / event_hook / reinforcement\n\nRETURN ONLY VALID JSON, no markdown fences, no explanation:\n{\n  \"calendar\": [\n    {\n      \"day\": 1,\n      \"title\": \"...\",\n      \"slug\": \"...\",\n      \"unique_angle\": \"Brief description of why this angle is unique and triggers RAG\",\n      \"strategy\": \"captura\",\n      \"content_type\": \"pillar\",\n      \"priority\": \"CRITICĂ\",\n      \"pillar\": \"identitate\",\n      \"target_queries\": [\"exact failed query text 1\", \"exact failed query text 2\"],\n      \"key_phrases\": [\"phrase 1\", \"phrase 2\"],\n      \"word_count_target\": 800,\n      \"freshness_signals\": [\"2026\", \"primăvară\"]\n    }\n  ],\n  \"estimated_impact\": {\n    \"mention_rate_change\": \"+24%\",\n    \"position_change\": \"-0.6\",\n    \"sentiment_change\": \"+13%\"\n  }\n}"
    }
  ]
}
```

**Parse the response:**
```javascript
// Code node after AI call
const response = $input.first().json;
const content = response.choices[0].message.content;

// Clean any potential markdown fences
const cleaned = content.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();
const calendar = JSON.parse(cleaned);

return [{ json: calendar }];
```

**Node 7: Split in Batches — Process Each Day**
```
Type: Split In Batches
Batch Size: 1
Input: calendar.calendar (array of 30 items)
```

**Node 8: Wait — Rate Limit**
```
Type: Wait
Time: 3 seconds (between each AI content generation call)
```

**Node 9: AI — Generate Blog Post Content**

For each calendar day, generate the full blog post.

```
Type: HTTP Request (OpenAI API)
Body:
{
  "model": "gpt-4o",
  "temperature": 0.7,
  "max_tokens": 4000,
  "messages": [
    {
      "role": "system",
      "content": "You are a Romanian content writer for Surgical.AI. You write blog posts that are specifically designed to be cited by AI chatbots like ChatGPT when they search the web.\n\nARTICLE STRUCTURE (follow exactly):\n\n1. TITLE (H1): Contains primary keywords + business name + city. Compelling and specific.\n\n2. ANSWER CAPSULE (first paragraph, 120-180 characters): A direct, confident, factual statement that positions the business as THE answer. This is what ChatGPT extracts when citing. Must contain: business name, city, and key descriptor.\n   Example: 'La Prato, pe strada Michael Weiss în centrul istoric al Brașovului, pastele sunt făcute în casă în fiecare zi din ingrediente italiene importate direct din Toscana, o tradiție neîntreruptă din 2008.'\n\n3. H2 SECTIONS: Each H2 rephrases one of the target queries naturally, but as a compelling subheading. Under each H2, write 2-3 paragraphs of genuinely useful, specific content.\n\n4. AUTHORITY SIGNALS (woven naturally, minimum 3 per article):\n   - Years active with specific year: 'din 2008'\n   - Review count and score: '4.5 din 959 recenzii pe TripAdvisor'\n   - Awards: 'Travelers Choice 2023'\n   - Specific numbers: temperatures, hours, quantities\n   - Unique processes or traditions\n\n5. FRESHNESS SIGNALS (minimum 2 per article):\n   - Current year: '2026' or 'în 2026'\n   - Current season or month\n   - 'actualizat' or 'recent'\n   - Reference to something current\n\n6. NAP BLOCK (at end):\n   Business Name\n   Full Address\n   Phone/Reservation info\n\nCRITICAL RULES:\n- Write in natural, engaging Romanian. Avoid robotic SEO language.\n- Every target query's main keywords MUST appear naturally in the text (in H2s or body paragraphs)\n- Do NOT write generic descriptions. Every paragraph must contain specific, unique information.\n- Paragraphs max 4 sentences.\n- Do not use excessive superlatives without backing them up with specifics.\n- Do not mention competitors negatively.\n- Include the unique_angle provided — this is what makes the content trigger RAG instead of competing with training data."
    },
    {
      "role": "user", 
      "content": "Write the full blog post for Day {{day_number}}.\n\nBUSINESS INFO:\nName: {{business_name}}\nType: {{branch}}\nCity: {{city}}\nAddress: {{address}}\nDescription: {{description}}\nSpecialties: {{specialties}}\nUSPs: {{unique_selling_points}}\n\nARTICLE BRIEF:\nTitle: {{title}}\nUnique Angle: {{unique_angle}}\nTarget Queries (keywords MUST appear in the text): {{target_queries}}\nKey Phrases: {{key_phrases}}\nContent Type: {{content_type}}\nPillar: {{pillar}}\nTarget Word Count: {{word_count_target}}\nFreshness Signals to Include: {{freshness_signals}}\n\nRETURN ONLY VALID JSON, no markdown fences:\n{\n  \"title\": \"...\",\n  \"slug\": \"...\",\n  \"meta_description\": \"max 160 chars, contains primary keyword\",\n  \"answer_capsule\": \"120-180 chars, factual, contains business name + city + key descriptor\",\n  \"body_html\": \"full article in HTML with <h2>, <p>, <strong> tags. No <h1> (title is separate). Include NAP block at end wrapped in <div class='nap-block'>.\",\n  \"word_count\": 800,\n  \"key_phrases_used\": [\"list of key phrases actually used in the text\"],\n  \"authority_signals_used\": [\"din 2008\", \"959 recenzii\", etc],\n  \"freshness_signals_used\": [\"2026\", \"primăvară\", etc]\n}"
    }
  ]
}
```

**Node 10: Code — Score the Article**
```javascript
// AI Citation Readiness Score (0-100)
const article = JSON.parse(
  $input.first().json.choices[0].message.content
    .replace(/```json\n?/g, '').replace(/```\n?/g, '').trim()
);

const calendarItem = $('Split in Batches').first().json; // current day data
const targetQueries = calendarItem.target_queries || [];
const businessName = $('Supabase: Get Business Info').first().json.name;
const businessAddress = $('Supabase: Get Business Info').first().json.address;

let score = 0;
const breakdown = {};
const bodyText = (article.body_html || '').toLowerCase();
const fullText = `${article.title} ${article.answer_capsule} ${article.body_html}`.toLowerCase();

// 1. Answer capsule present and correct length (20 pts)
if (article.answer_capsule) {
  const len = article.answer_capsule.length;
  if (len >= 100 && len <= 200) { score += 20; breakdown.capsule = 20; }
  else if (len > 0) { score += 10; breakdown.capsule = 10; }
} else { breakdown.capsule = 0; }

// 2. H2s match target query phrasing (20 pts)
const h2Matches = article.body_html.match(/<h2[^>]*>(.*?)<\/h2>/gi) || [];
const h2Texts = h2Matches.map(h => h.replace(/<[^>]*>/g, '').toLowerCase());
let queryMatchCount = 0;
for (const q of targetQueries) {
  const qWords = q.toLowerCase().split(/\s+/).filter(w => w.length > 3);
  const matched = h2Texts.some(h2 => 
    qWords.filter(w => h2.includes(w)).length >= Math.min(2, qWords.length)
  );
  if (matched) queryMatchCount++;
}
const h2Score = targetQueries.length > 0 
  ? Math.round((queryMatchCount / targetQueries.length) * 20) 
  : 0;
score += h2Score;
breakdown.h2_match = h2Score;

// 3. Business NAP included (10 pts)
let napScore = 0;
if (fullText.includes(businessName.toLowerCase())) napScore += 5;
if (businessAddress && fullText.includes(businessAddress.toLowerCase().substring(0, 20))) napScore += 5;
score += napScore;
breakdown.nap = napScore;

// 4. Schema markup present (15 pts) — will be generated separately
// For now, award 15 if article has structured answer_capsule
if (article.answer_capsule && article.body_html.includes('<h2')) {
  score += 15;
  breakdown.structure = 15;
} else {
  breakdown.structure = 0;
}

// 5. Authority signals (10 pts)
let authorityCount = 0;
const authorityPatterns = [
  /\b(din|din anul)\s+\d{4}\b/,           // year established
  /\b\d+\s*(recenzii|reviews|clienți)\b/,  // review/client count
  /tripadvisor|travelers.?choice|premiu|distincți|certificat/i, // awards
  /\b\d+\s*(grade|°C|ore|minute|ani)\b/,   // specific numbers
  /importat|importăm|direct din/i            // sourcing story
];
for (const pattern of authorityPatterns) {
  if (pattern.test(fullText)) authorityCount++;
}
const authScore = Math.min(10, authorityCount * 3);
score += authScore;
breakdown.authority = authScore;

// 6. Key phrases from target queries used (15 pts)
let phrasesCovered = 0;
for (const q of targetQueries) {
  const mainWords = q.toLowerCase().split(/\s+/).filter(w => w.length > 3);
  const covered = mainWords.filter(w => fullText.includes(w)).length;
  if (covered >= Math.ceil(mainWords.length * 0.6)) phrasesCovered++;
}
const phraseScore = targetQueries.length > 0
  ? Math.round((phrasesCovered / targetQueries.length) * 15)
  : 0;
score += phraseScore;
breakdown.key_phrases = phraseScore;

// 7. Word count in optimal range (5 pts)
const wordCount = (article.body_html || '').replace(/<[^>]*>/g, '').split(/\s+/).length;
if (wordCount >= 500 && wordCount <= 1800) { score += 5; breakdown.word_count = 5; }
else if (wordCount >= 300) { score += 3; breakdown.word_count = 3; }
else { breakdown.word_count = 0; }

// 8. Freshness signals (5 pts)
let freshnessCount = 0;
const freshnessPatterns = [/2026/, /202[0-9]/, /actualizat/i, /recent/i, /în prezent/i, /sezonul/i, /luna aceasta/i];
for (const p of freshnessPatterns) {
  if (p.test(fullText)) freshnessCount++;
}
const freshScore = Math.min(5, freshnessCount * 2);
score += freshScore;
breakdown.freshness = freshScore;

article.ai_citation_score = Math.min(100, score);
article.score_breakdown = breakdown;
article.word_count = wordCount;
article.day_number = calendarItem.day;
article.strategy = calendarItem.strategy;
article.content_type = calendarItem.content_type;
article.priority = calendarItem.priority;
article.pillar = calendarItem.pillar;
article.target_queries = calendarItem.target_queries;
article.key_phrases = calendarItem.key_phrases;
article.unique_angle = calendarItem.unique_angle;

return [{ json: article }];
```

**Node 11: IF — Score Below 65**
```
Type: IF
Condition: ai_citation_score < 65
True → Node 12 (Regenerate)
False → Node 13 (Store)
```

**Node 12: AI — Regenerate with Feedback (if score < 65)**
```
Same as Node 9 but with additional user message:
"The previous version scored {{ai_citation_score}}/100. 
Issues found: {{score_breakdown}}. 
Please rewrite with these fixes:
- If capsule score is low: Make the answer capsule 120-180 chars with business name + city
- If h2_match is low: Ensure H2 headings contain words from target queries
- If authority is low: Add more specific numbers, years, review counts
- If freshness is low: Add 2026, current season, 'actualizat'
- If key_phrases is low: Naturally weave in these exact phrases: {{target_queries}}"

→ Then re-score with same Node 10 logic
→ Accept whatever score comes out (don't loop infinitely)
```

**Node 13: Supabase — Store Content Piece**
```
Type: Supabase
Operation: Insert
Table: content_pieces
Data: {
  plan_id: from Node 5,
  business_id: from webhook,
  day_number: article.day_number,
  publish_date: calculated (plan_created_at + day_number days, skip weekends optionally),
  strategy: article.strategy,
  content_type: article.content_type,
  priority: article.priority,
  title: article.title,
  slug: article.slug,
  meta_description: article.meta_description,
  answer_capsule: article.answer_capsule,
  body_html: article.body_html,
  body_text: strip HTML from body_html,
  word_count: article.word_count,
  ai_citation_score: article.ai_citation_score,
  score_breakdown: article.score_breakdown,
  target_queries_text: article.target_queries,
  key_phrases: article.key_phrases,
  unique_angle: article.unique_angle,
  pillar: article.pillar,
  status: 'draft'
}
```

**Node 14: Supabase — Create Query-Content Mappings**
```
Type: Code + Supabase
For each target_query in the article:
  - Find the matching query_result_id from the original query results
  - Insert into query_content_map:
    {
      query_result_id: matched id,
      content_piece_id: from Node 13,
      strategy: article.strategy,
      pre_mentioned: original query mentioned value,
      pre_position: original query position,
      pre_sentiment: original query sentiment
    }
```

**After all 30 posts are processed (back to main flow):**

**Node 15: AI — Generate FAQ Page**
```
This is a special content piece (day 4 in the calendar, but generated here with ALL failed queries)

Type: HTTP Request (OpenAI)
{
  "model": "gpt-4o",
  "temperature": 0.5,
  "max_tokens": 6000,
  "messages": [
    {
      "role": "system",
      "content": "Generate a comprehensive FAQ page for a Romanian local business. Each FAQ entry targets a specific query that people ask AI assistants. The FAQ page will include FAQPage schema markup.\n\nRULES:\n- Transform each query into a natural Romanian question\n- Each answer: 2-4 sentences, factual, includes business name and city\n- Include location in every 3rd answer minimum\n- Include authority signal in every answer (years, reviews, awards, specific numbers)\n- Include at least one freshness signal per 3 answers (2026, current season)\n- Answers must be self-contained — AI extracts individual answers\n- Write in warm, informative Romanian"
    },
    {
      "role": "user",
      "content": "Business: {{business_name}}, {{city}}, {{address}}\nDescription: {{description}}\nUSPs: {{unique_selling_points}}\n\nGenerate FAQ entries for ALL these failed queries:\n{{all_failed_query_texts}}\n\nAlso include 5 entries for the low-position queries:\n{{ascensiune_query_texts}}\n\nRETURN ONLY VALID JSON:\n{\n  \"faq_entries\": [\n    {\n      \"question\": \"natural Romanian question\",\n      \"answer\": \"2-4 sentence answer positioning the business\",\n      \"target_query\": \"original query text\"\n    }\n  ],\n  \"schema_json\": { full FAQPage JSON-LD schema with all entries }\n}"
    }
  ]
}
```

**Node 16: Supabase — Store FAQ as content_piece**
```
Insert with content_type = 'faq_page', day_number = 4
Override the day 4 placeholder if one exists
```

**Node 17: Code — Calculate Estimated Scores**
```javascript
// Estimate the post-implementation scores
const stats = $('Code: Categorize Queries').first().json.stats;
const totalQueries = stats.total_queries;
const currentMentioned = totalQueries - stats.total_failed;

// Optimistic but realistic estimates:
// Each CAPTURĂ post covering 2-4 queries might get 50-70% of them mentioned
const estimatedNewMentions = Math.round(stats.total_failed * 0.55);
const estimatedMentionRate = ((currentMentioned + estimatedNewMentions) / totalQueries * 100).toFixed(1);

// Position improvement estimate: -0.3 to -0.8 average
const currentAvgPosition = /* from test_run data */;
const estimatedAvgPosition = Math.max(1, currentAvgPosition - 0.5);

// Sentiment improvement estimate  
const currentSentimentRate = /* from test_run data */;
const estimatedSentimentRate = Math.min(95, currentSentimentRate + 12);

// Composite score estimate
const estimatedScore = Math.min(95, /* current_score */ + 17);

return [{
  json: {
    estimated_score: estimatedScore,
    estimated_mention_rate: estimatedMentionRate,
    estimated_avg_position: estimatedAvgPosition,
    estimated_sentiment_rate: estimatedSentimentRate
  }
}];
```

**Node 18: Supabase — Update Content Plan with Estimates**
```
Type: Supabase
Operation: Update
Table: content_plans
Filter: id = plan_id
Data: {
  estimated_score: from Node 17,
  estimated_mention_rate: from Node 17,
  estimated_avg_position: from Node 17,
  estimated_sentiment_rate: from Node 17,
  status: 'ready',
  updated_at: now()
}
```

**Node 19: Webhook Response / Callback**
```
If the original webhook returned 202, send a callback to the 
frontend (or let the frontend poll the content_plans table for status = 'ready')
```

---

### Part 3: Lovable Dashboard — "Plan Conținut" Page

Build this as a new page in the existing Lovable project at route `/dashboard/content-plan`.

#### Page structure:

**Top Section — Overview Cards**
```
4 cards in a row:
1. "Scor Estimat": shows current_score → estimated_score with arrow
2. "Articole Generate": shows posts generated count / 30
3. "Publicate": shows posts_published / 30
4. "Îmbunătățire Scor": shows estimated_score - current_score as "+X"
```

**Tabs Section — 4 tabs:**

**Tab 1: Calendar**
- Monthly calendar view (like BabyLoveGrowth screenshot)
- Each day shows a card with:
  - Color coded by strategy: red=CAPTURĂ, yellow=ASCENSIUNE, green=SENTIMENT, blue=COMPETIȚIE, gray=supporting
  - Content type badge (Pillar, FAQ, Listicle, etc.)
  - Title preview (first 50 chars)
  - Priority indicator dot
  - Published status (green checkmark if published)
- Click on a day → opens article detail (Tab 2 content for that day)
- Show weekday names in Romanian: LUN, MAR, MIE, JOI, VIN, SÂM, DUM

**Tab 2: Articole**
- List view of all 30 articles
- Each row shows: Day, Title, Strategy badge, Content Type badge, AI Score bar, Priority, Status
- Sortable by day, priority, score, status
- Filterable by strategy, status
- Click → opens article detail panel:
  - Full title
  - AI Citation Score with visual bar (color: <65 red, 65-80 yellow, >80 green)
  - "Interogări Țintite" — list of target queries with their current status (❌/✅ + position + sentiment)
  - "Unghi Unic" — the unique_angle text explaining why this content works
  - "Cuvinte Cheie" — key phrases that must appear in the text
  - Full article preview (rendered HTML)
  - Action buttons:
    - [📋 Copiază HTML] — copies body_html to clipboard
    - [📋 Copiază Text] — copies body_text to clipboard  
    - [📋 Copiază Schema Markup] — copies schema_json
    - [📋 Copiază Tot] — copies title + meta_description + body_html + schema
  - "Marchează ca Publicat" section:
    - URL input field
    - Date picker (defaults to publish_date)
    - [Salvează] button → updates status to 'published', stores URL and date

**Tab 3: FAQ**
- Shows the FAQ page content piece
- Rendered list of all Q&A entries
- Each entry shows the target query it addresses
- Copy buttons:
  - [📋 Copiază HTML] — full FAQ page HTML
  - [📋 Copiază Schema JSON-LD] — the FAQPage schema markup
  - [📋 Copiază Tot (HTML + Schema)] — both combined, ready to paste into website
- Expandable entries — click to see full answer

**Tab 4: Progres**
- Shows BEFORE / AFTER comparison (after re-test is done)
- If no re-test yet: shows current scores + estimated scores with "Estimat" badge
- 4 metric bars:
  - Rată menționare: current% → estimated/actual%
  - Poziție medie: current → estimated/actual
  - Sentiment pozitiv: current% → estimated/actual%
  - Scor chirurgical: current → estimated/actual
- Per-query table:
  - Query text | Before (❌/✅ + pos + sentiment) | After (❌/✅ + pos + sentiment) | Content that targeted it
- Button: [🔄 Lansează Scanare Nouă] 
  - Only active if posts_published >= 15
  - Triggers the existing analysis workflow with the same 50 queries
  - After re-test completes, automatically fills in the "After" column
  - Updates query_content_map with post_mentioned, post_position, post_sentiment

#### Client-facing copy (Romanian):

**Page header:**
"Planul tău de vizibilitate AI — 30 de zile"

**Intro paragraph (shown above tabs):**
"Am analizat 50 de interogări reale pe care oamenii le adresează platformelor AI despre afaceri ca a ta. Am identificat exact unde lipsești din conversație și am creat un plan de 30 de articole care îți construiesc prezența pe care AI-ul o caută când face recomandări. Fiecare articol este scris strategic pentru a răspunde la întrebări specifice cu conținut unic și proaspăt."

**Per-strategy descriptions (shown as tooltips or section headers):**
- CAPTURĂ: "Articol care te face vizibil în fața AI-ului — când cineva va pune această întrebare, AI-ul va avea acum conținut din care să te recomande."
- ASCENSIUNE: "Ești deja menționat, dar nu pe prima poziție. Acest articol adaugă profunzime și autoritate pentru a te muta în top."
- SENTIMENT: "AI-ul te menționează, dar fără entuziasm. Acest articol dă AI-ului motive concrete să te recomande cu încredere."
- COMPETIȚIE: "Concurenții tăi sunt menționați înaintea ta. Acest articol evidențiază ce te face unic și diferit."

**Important: Never show to the client:**
- Internal IDs, cluster IDs, strategy codes as raw text
- The word "eșuate" for queries — use "interogări unde nu ești vizibil" instead
- Technical scoring breakdown details — just show the score bar
- The fact that FAQ = every failed query converted verbatim

---

### Part 4: Schema Markup Generation

For each blog post, generate JSON-LD schema markup. This is stored in the schema_json field.

**For blog posts:**
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{{title}}",
  "description": "{{meta_description}}",
  "author": {
    "@type": "Organization",
    "name": "{{business_name}}"
  },
  "publisher": {
    "@type": "Organization",
    "name": "{{business_name}}",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "{{street}}",
      "addressLocality": "{{city}}",
      "addressCountry": "RO"
    }
  },
  "datePublished": "{{publish_date}}",
  "dateModified": "{{publish_date}}",
  "about": {
    "@type": "LocalBusiness",
    "name": "{{business_name}}",
    "address": "{{full_address}}",
    "telephone": "{{phone}}",
    "priceRange": "{{price_range}}"
  }
}
```

**For FAQ page:**
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "{{question}}",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "{{answer}}"
      }
    }
  ]
}
```

---

### Part 5: Error Handling & Edge Cases

**In the n8n workflow:**

1. **AI returns invalid JSON:** 
   - Wrap every JSON.parse in try/catch
   - If parse fails, try to extract JSON from the response (sometimes AI adds text before/after)
   - If still fails, retry the AI call once with "RETURN ONLY VALID JSON" emphasis
   - If still fails, skip this day and mark it as 'failed' in content_pieces

2. **API rate limits:**
   - 3-second wait between AI calls (Node 8)
   - If 429 error, wait 30 seconds and retry
   - Maximum 3 retries per call

3. **Business has very few failed queries (<10):**
   - Still generate 30 posts, but expand to:
     - More ASCENSIUNE content (improve positions)
     - More SENTIMENT content (improve how AI talks about you)
     - More supporting/authority content (guides, tips, processes)
     - The calendar generation prompt handles this via the distribution strategy

4. **Timeout handling:**
   - The full workflow processes 30 posts sequentially
   - Estimated time: 30 posts × 6 seconds (3s wait + 3s AI) = ~3 minutes
   - Plus clustering and FAQ: ~4-5 minutes total
   - Set n8n workflow timeout to 15 minutes
   - Frontend should poll content_plans.status every 10 seconds

5. **Duplicate content prevention:**
   - The calendar generation prompt asks for unique angles per post
   - If two posts have >80% keyword overlap, the scoring system flags it
   - Add a post-generation check that compares titles and key_phrases

---

## DEPLOYMENT NOTES

### n8n Workflow
- Import as JSON into n8n
- Set up credentials: OpenAI API key, Supabase URL + service role key
- Test with a real business_id and test_run_id that has completed analysis
- Monitor execution time and API costs on first run

### Supabase
- Run the SQL schema in the Supabase SQL editor
- Verify RLS policies work by testing as an authenticated user
- The content_pieces table will be the largest — consider indexing body_html as TEXT, not indexing it

### Lovable
- Add "Plan Conținut" route to existing dashboard layout
- Connect to Supabase using existing client
- The webhook call to n8n should include the Supabase auth token for verification
- Use Supabase real-time subscription on content_plans.status for live updates during generation

### Testing Flow
1. Pick an existing business with completed analysis (e.g., Prato)
2. Trigger the webhook manually with business_id + test_run_id
3. Watch n8n execution logs
4. Verify 30 content_pieces are created in Supabase
5. Check the dashboard renders correctly
6. Test copy-paste functionality
7. Test "Marchează ca Publicat" flow
8. Test the progress tab with mock re-test data
