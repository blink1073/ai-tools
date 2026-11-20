# AI Tells

Word and phrase patterns that mark text as machine-drafted, distilled
from the ai-tells Vale style in mastra-ai/mastra
(github.com/mastra-ai/mastra/tree/main/docs/styles/ai-tells, 137 rules,
fetched 2026-11-19). POS-sequence rules are reduced to word lists. The
`prose` skill audits every draft against this list. When a pattern here
conflicts with a checklist rule, the checklist wins.

## Filler and hedging

Delete the phrase. The sentence reads the same without it.

- Verbosity: "in order to", "for the purpose of", "with the aim of",
  "so as to", "serves to", "tends to", "is capable of", "is able to",
  "has the ability to", "has the potential to", "due to the fact
  that", "the fact that", "it is clear that", "it can be seen that"
- Quantity padding: "a wide range of", "a variety of", "an abundance
  of", "a multitude of", "numerous", "countless", "innumerable"
- Throat-clearing: "It's important to note that", "It should be noted
  that", "It bears mentioning", "It goes without saying", "Needless to
  say", "Generally speaking", "By and large", "For the most part",
  "All things considered", "That being said", "Having said that", "To
  be sure", "As such", "In a sense", "as you'd expect"
- Stacked hedges: "could potentially", "may possibly", "might
  conceivably"
- Performative sincerity: "to be honest", "to be frank", "frankly,",
  "in all honesty", "if I'm being honest", "my honest take"
- Emphatic singletons: "a single", "any one", "the single", "a lone",
  "its sole", "the mere", "a singular"
- Defensive concessions: "This may seem X, but Y", "It might sound X,
  but Y", "Admittedly, X, but Y", "Granted, X, but Y", "To be fair, X,
  but Y", "At first glance, X, but Y"
- Empty modifiers before a noun: "various", "certain", "respective",
  "given", "particular"
- Trailing participle padding: "highlighting its importance",
  "underscoring the need", "demonstrating its commitment", "ensuring a
  seamless experience", "paving the way for", "reflecting broader
  trends", "cementing its place"
- "belt and suspenders"

Rules: FillerPhrases, FillerIntensifier, HedgingPhrases,
DefensiveHedges, StackedHedges, EmptyPadding, EmptyPaddingStacked,
ParticipialPadding, RedundantPrecaution.

## Metacommentary and structure announcements

Cut the announcement. Present the content itself.

- "This matters because", "This distinction matters", "This is
  important because", "The key here is", "The point here is", "The
  insight here is"
- Bold callouts: "**Key insight:**", "**Key takeaway:**", "**Note:**",
  "**Important:**", "**Bottom line:**"
- Consequence pronouncements: "This enables X.", "This ensures X.",
  "This allows X.", "This provides X.", "This means X."
- Framing crutches: "At its core", "At its heart", "Think of it as",
  "This is where X comes in", "In the real world"
- Structure announcements as headings or leads: "What You'll Learn",
  "Here's a breakdown of", "Here is an overview of", "The following
  sections will", "This guide will walk you through", "Deep Dive",
  "Under the Hood", "Why It Matters", "A Closer Look", "Final
  Thoughts", "Wrapping Up", "The Takeaway", "The Big Picture"
- Unpack prompts: "Let's unpack", "Let's break this down", "Let's dive
  into", "Let me explain", "Let's walk through"
- Counted forecasts: "There are three reasons", "The following two",
  "falls into three categories", "Two key pillars", "split into four
  phases"
- Ordinal scaffolding: "Firstly", "Secondly", "The first takeaway",
  "The second reason", "The third step is"
- Label colons: "The catch:", "The kicker:", "The upshot:", "The
  tradeoff:", "The lesson:", "The payoff:"

Rules: Metacommentary, StructureAnnouncements, AnnouncementHeadings,
ExplainerHeadings, ExplainerLeads, WrapUpHeadings, ListIntroductions,
LabelAndExplain, CataphoricForecasting, SequencingMarkers,
UnpackExplore.

## Contrastive formulas

State the positive claim on its own. Drop the negated twin.

- "It's not just X, it's Y", "X isn't Y. It's Z", "These aren't X.
  They're Y", "This doesn't mean X. It means Y", "X is more than Y;
  it's Z"
- "Not only X, but also Y", "not because X, but because Y"
- Telegraphic negation: "no setup, no config, no hassle", a
  clause-ending ", no X." fragment
- Negated absolutes: "with no X or Y", "requires neither X nor Y", "No
  X is required", "Zero configuration needed", "Nothing is hidden",
  "None of these X", "ships with zero overhead"
- False balance: "both sides of the argument", "each side has merit",
  "a balanced approach", "nuanced understanding", "there is no simple
  answer", "depends on various factors", "case-by-case basis"
- False exclusivity: "nobody talks about", "what most people miss",
  "the dirty secret", "the open secret", "the elephant in the room",
  "the hidden cost", "the unspoken truth"
- Strawman tails: ", rather than doing X", ", instead of the obvious",
  ", not the other way around"
- Coordinated reveals: ", and only the X", ", and nothing else"
- Pseudo-clefts: "What you actually need is", "All you have to do is",
  "The only thing that matters is", "Where this shines is"

Rules: ContrastiveNegation, ContrastiveFormulas, NegatedPair,
NegatedObject, NegatedSubject, FalseBalance, FalseExclusivity,
StrawmanContrast, CoordinatedReveal, PseudoCleft.

## Puffed-up modifiers and marketing

Delete the modifier or replace it with the measurable fact.

- Adjective-noun pairs to stop pairing: "seamless", "pivotal",
  "robust", "comprehensive", "innovative", "sophisticated", "holistic",
  "transformative", "groundbreaking", "unparalleled", "unprecedented",
  "intricate", "multifaceted"
- Overused vocabulary: "delve", "underscore", "leverage", "navigate",
  "harness", "embark", "foster", "elevate", "bolster", "streamline",
  "empower", "unleash", "supercharge", "turbocharge", "seamlessly",
  "actionable", "impactful", "scalable", "synergy", "paradigm",
  "myriad", "plethora", "nuanced", "granular", "meticulous",
  "ubiquitous", "cornerstone", "catalyst", "state-of-the-art",
  "best-in-class", "world-class", "next-generation", "resonate"
- Marketing headings: "The Ultimate Guide", "The Power of", "The Magic
  of", "Mastering", "Unlocking", "The Future of", "The Art of",
  "Revolutionizing"
- Puffery: "nestled in", "a hub for", "a beacon of", "a testament to",
  "renowned for", "rich cultural heritage", "vibrant community", "has
  emerged as", "left an indelible mark"
- Strategy buzzwords: "flywheel", "moat", "north star", "network
  effects", "first-mover advantage", "land grab"
- Urgency inflation: "cannot be overstated", "more important than
  ever", "has never been more critical", "the stakes have never been
  higher", "at a crossroads", "at a critical juncture", "in an
  increasingly complex world"
- Compound cliches: "rich tapestry", "delicate balance", "crucial
  role", "pivotal role", "cutting-edge", "game-changer", "paradigm
  shift", "sea change", "double-edged sword", "slippery slope", "tip
  of the iceberg", "paving the way", "sets the stage", "unlock the
  potential", "move the needle", "deeply rooted", "the hallmark of"
- Calling a thing "named X" when no naming happened

Rules: AIAdjectiveNounPairs, NamedAdjective, PromotionalPuffery,
MarketingHeadings, StrategyBuzzwords, UrgencyInflation,
OverusedVocabulary, OverusedVocabularyVerbs, ResonateOveruse,
AICompoundPhrases.

## Anthropomorphic and social polish

Systems behave. They don't want, decide, or feel. Answer the reader
without flattering them.

- Systems as minds: code or a component that "wants", "decides",
  "knows", "asks", "answers", "trusts", "guesses", "pretends", "gets
  confused", "teaches", "learns", "tells you to"
- Personified effort: "pays for itself", "pays dividends", "pulls its
  weight", "does the heavy lifting", "justifies its existence",
  "deserves a closer look", "stands on its own", "speaks for itself",
  "behaves itself", "sorts itself out", "earns its place"
- Feelings for software: "benign", "brittle", "noisy", "generous",
  "healthy", "honest" describing non-living things
- Sycophancy: "Great question", "Excellent question", "You're
  absolutely right", "Certainly", "Of course", "I'm glad you asked",
  "Absolutely" as an opener, "I couldn't agree more"
- Hollow acknowledgment: "names X without fixing it", "all diagnosis
  and no treatment"

Rules: AnthropomorphicAdjectives, AnthropomorphicCognition,
AnthropomorphicJustification, SycophancyMarkers,
HollowAcknowledgment.

## Figurative verbs

When the verb is a metaphor, name the mechanism instead.

- Carry: "carries weight", "carries baggage", "carries risk", "the
  field carries no prefix", "carries state"
- Cast: "casts doubt", "casts a shadow", "casts in a new light"
- Clear: "clears CI", "clears the checks", "clears on retry"
- Demand: "demands attention", "demands scrutiny", "demands a second
  look"
- Disguise: "dressed up as", "masquerading as", "in disguise", "passes
  for", "in sheep's clothing"
- Draw: "draws on", "draws inspiration", "draws a distinction",
  "draws criticism", "draws to a close"
- Earn: "earns its place", "earns the name", anything "earns" not
  about wages
- Fall: "falls short", "falls flat", "falls apart", "falls within
  scope", "falls through the cracks", "falls by the wayside"
- Fire: "the rule fires", "fires on every push", "misfires"
- Hold: "holds true", "holds water", "holds up under scrutiny",
  "holds weight", "the pattern holds"
- Keep: "keeps it green", "keeps the cache warm", "keeps X honest"
- Land: "the PR lands", "lands cleanly", "landed last week", "lands
  the fix"
- Lend: "lends itself to", "lends credibility", "lends an air of"
- Live: "the config lives in", "logic lives here", "lives and dies"
- Loud: "fails loudly", "announces itself", "a loud signal"
- Mint: "mints a new token" outside money
- Metaphor nouns: "reach", "wrinkles", "story", "knobs", "surface",
  "grain", "lens", "seams", "dead end", "blind spot", "cascade",
  "headline number"
- Own: "owns the bug", "owns the decision" when no literal ownership
  exists
- Pay: "pays off", "pays the price", "at no cost", "buys you time",
  "costs three hits", "foot the bill", "settle the tab"
- Quantity flourishes: "a handful of", "a slew of", "a ton of", "a
  plethora of", "a wealth of", "a trove of", "an array of", "a
  constellation of"
- Quiet: "stays quiet", "silently drops", "goes unnoticed", "falls
  silent"
- Reach: "reaches for", "reaches it" for literal endpoint nouns
- Ride: "rides on whether", "along for the ride", "rides the
  pipeline", "hitches a ride"
- Run: "runs deep", "runs the gamut", "runs counter to", "runs on
  fumes", "ran its course", "themes run through"
- See: "sees heavy use", "saw a spike", "2024 saw the arrival"
- Settle: "settles the question", "the dust settles", "far from
  settled"
- Shape: "shapes the design", "X-shaped" outside geometry
- Sit: "sits at the intersection", "sits within", "sits idle", "sits
  on the fence"
- Stay: "stays clean", "stays green", "stays out of the way", "stays
  flat"
- Strike: "strikes a chord", "strikes the right note", "struck gold"
- Surface: "issues surfaced", "surfaces a bug", "nothing surfaced"
- Sweep: "sweeps under the rug", "in one fell swoop", "a sweeping
  change"
- Travel: "data travels through", "the value travels with it"
- Trip: "trips the check", "trips it"
- Win: "wins", "quick win", "win-win", "comes out on top", "beats"
  outside competition
- Worth: "worth its weight", "worth calling out", "it's worth noting"
- Bare idioms: "comes down to", "boils down to", "blast radius",
  "walk back", "move the goalposts", "in lockstep", "covers ground",
  "stands up a service", "buries it in", "for good"
- Literal verbs standing in for "hold/name/reach" with no object

Rules: FigurativeBreeds, FigurativeCarries, FigurativeCasts,
FigurativeClears, FigurativeDemands, FigurativeDisguises,
FigurativeDraws, FigurativeEarns, FigurativeFalls, FigurativeFires,
FigurativeHolds, FigurativeIdioms, FigurativeKeeps, FigurativeLands,
FigurativeLends, FigurativeLives, FigurativeLoud, FigurativeMints,
FigurativeNouns, FigurativeOwns, FigurativePays,
FigurativeQuantities, FigurativeQuiet, FigurativeReaches,
FigurativeRides, FigurativeRuns, FigurativeSees, FigurativeSettles,
FigurativeShape, FigurativeSits, FigurativeStays, FigurativeStrikes,
FigurativeSurfaces, FigurativeSweeps, FigurativeTravels,
FigurativeTrips, FigurativeWins, FigurativeWorth, BareHolds,
BareNames, BareReaches.

## Metaphor families

Replace the figure with the operation it hides.

- Journey: "along the way", "paves the way", "down the road", "down
  the line", "path forward", "on the road to", "the journey from",
  "every step of the way"
- Growth: "nascent", "fledgling", "embryonic", "cultivate", "nurture",
  "in its infancy", "organic growth", "incubate", "gestate"
- Motion: "feeds into", "leans on", "baked in", "drives", "sheds
  light", "sheds weight", "crowds out", "dwarfs", "stranded"
- Mortality: a system that "dies", "survives" a restart, "outlives"
  its version, "for its entire life"
- Depletion: "exhausts its budget", "starves X of", "stalls on",
  "degrades on"
- Enforcement: "gate", "armed guard", "teeth", "toothless", "polices",
  "keeps it honest", "floods", "governs", "escalates to", "stands in
  the way"
- Evasion: "slips through", "lets it through", "sneaks in", "snuck
  past", "sidesteps", "goes unnoticed", "routes around"
- Fusion: "folds into", "collapses to", "absorbs", "fuses with",
  "couples to"

Rules: JourneyMetaphors, GrowthMetaphors, MotionMetaphors,
MortalityMetaphors, DepletionMetaphors, EnforcementMetaphors,
EvasionMetaphors, FusionMetaphors.

## Conclusion and announcement formulas

End on the fact, never on the flourish.

- Conclusion markers: "In conclusion", "In summary", "To summarize",
  "To sum up", "In closing", "Ultimately,", "All in all", "At the end
  of the day", "When all is said and done", "The bottom line is", "In
  the final analysis", "Overall,"
- Mic-drop sentences: "It matters.", "That's the point.", "Simple.",
  "Full stop.", "And it shows.", "Period.", "X, not Y.", "Clean X,
  clear Y.", "One X.", "Just X."
- Mic-drop headings: "X, not Y", "X over Y", "X first, Y second", "X,
  never Y"
- Closing pleasantries: "I hope this helps", "Feel free to ask", "Let
  me know if you have any questions", "Happy to help", "Best of
  luck", "Happy coding"
- Restatement markers: "In other words", "Simply put", "Put
  differently", "To put it another way", "To clarify", "More
  precisely", "Which is to say", "What this means is"
- Summative appositives: ", a pattern that X", ", a trade-off that Y",
  ", which is exactly the point"
- Point verdicts: "that's the whole point", "the point is X"
- Opening cliches: "In today's fast-paced world", "In the realm of",
  "In the world of", "When it comes to", "Picture this", "Gone are
  the days", "Whether you're a", "You might be wondering", "Look no
  further", "Without further ado"
- Affirmative formulas: "Here's the thing", "Here's the kicker",
  "That's the beauty of it", "and that's exactly why", "The truth
  is", "Pro tip", "Hot take", "Spoiler alert", "Let that sink in"
- Narrative pivots: "something shifted", "everything changed", "and
  then it clicked", "that changed everything", "flipped the script",
  "rewrote the rules"

Rules: ConclusionMarkers, MicDrop, MicDropHeadings, ClosingPleasantries,
RestatementMarkers, SummativeAppositive, PointVerdict, OpeningCliches,
AffirmativeFormulas, NarrativePivots.

## Rhetorical framing

Ask and answer plainly. Don't stage a dialogue with yourself.

- Rhetorical prompts: "Ask yourself:", "The test:", "Here's the test:",
  "When Xing Y, ask:", "The question to ask is:"
- Self-answers: "The result? X.", "The catch? X.", "The bottom line?
  X.", "The kicker? X."
- Abstract-subject verdicts: "This tension is X", "This asymmetry
  matters", "That trade-off means X", "This gap is the point"
- Universal claims: "All X are Y", "Every request validates X",
  "handles every case", "prevents all errors", "All tests pass"
- Self-reference: "as mentioned above", "as we saw earlier", "recall
  that", "as previously noted"
- Scope partitions: "On the caching side,", "At the same time,",
  "X-side, Y"
- Serves-as dodges: "serves as a", "stands as a", "marks a pivotal
  moment", "represents a significant step"
- Vague attributions: "experts say", "studies show", "critics argue",
  "the evidence suggests", "industry observers", "a growing body of
  research"
- Incomplete comparisons: "significantly faster", "notably better"
  without the than-clause
- Absolute assertions: "the only way to", "the only way forward",
  "there is no other way", "make no mistake", "there's no denying"
- "Despite these challenges", "despite its limitations"
- Emphatic copula: bold or italic emphasis on "is", "never", "always",
  "actually", "really"
- Shell-noun copulas: "The catch is that", "The trick is whether",
  "The reason is simply that"

Rules: RhetoricalDevices, RhetoricalSelfAnswer, AbstractionSubject,
UniversalSubject, UniversalObject, SelfReference, ScopePartition,
ServesAsDodge, VagueAttributions, IncompleteComparison,
AbsoluteAssertions, DespiteChallenges, EmphaticCopula,
ShellNounCopula.

## Syntax and register

Fix the sentence shape along with the words.

- Punctuation tells: em dashes and en dashes, "--", semicolon joins
  between independent clauses ("the test passed; the suite is
  green."), full sentences after a colon. The checklist bans em
  dashes and "--", and the semicolon and colon rules add to that.
- Parallel staccato: "The parser reads. The validator checks. The
  writer emits." chains of three short subject-verb sentences
- Stacked anaphora: "No X. No Y. No Z.", "It's X. It's Y. It's Z.",
  "Every X, every Y, every Z."
- Verb tricolons: "validating X, enforcing Y, and ensuring Z". At most
  one three-item verb list per paragraph, and prefer two or four items
  when a list is needed
- Noun strings: four or more bare nouns in a row
- Nominalized scope changes: "the widening of X", "the tightening of
  Y" instead of "X widened", "Y tightened"
- Consequence tails: ", so the value stays X", ", thereby leaving Y",
  ", making it Z", ", resulting in W"
- Formal register verbs: "utilize", "facilitate", "commence",
  "terminate", "ascertain", "endeavour", "operationalize",
  "incentivize", "optimize", "maximize", "minimize", "implement",
  "prioritize", "conceptualize". The plain words exist for every one:
  "use", "help", "start", "end", "find out", "build", "rank",
  "frame", "tune", "raise", "lower".
- Formal transitions: "Moreover", "Furthermore", "Additionally",
  "Nevertheless", "Nonetheless", "Conversely", "Accordingly", "Thus",
  "Therefore", "Notably", "Importantly", "Crucially", "That is to
  say", "In the same vein"
- "Ship" as a verb for commit, merge, or release
- Claimed spontaneity: "falls out naturally", "emerges naturally", "a
  natural consequence", "naturally follows"
- House compounds: never call the project's own conventions "house
  style", "house tic", or "house voice". Write "project style"
  instead.
- Colloquial assessments: "the joke lands", "that's the move", "the
  smart move", "what really matters", "comes in handy"
- Sentence openers on "Under X," ("Under this scheme, the parser
  rejects...")

Rules: EmDashUsage, DoubleHyphen, SemicolonUsage, ColonUsage,
ParallelStaccato, StackedAnaphora, VerbTricolon, VerbTricolonDensity,
NounString, NominalizedScopeChange, ConsequenceClause,
ConsequenceParticiple, FormalRegister, FormalTransitions, ShipOveruse,
OrganicConsequence, HouseStyle, ColloquialAssessments, UnderRegime.
