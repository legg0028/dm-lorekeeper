# Campaign pages to link

Use this reference as the canonical page lookup list. This file is the only source for the index update rules and the linking rules. Other skill files point here.

## Index update rules


- **What to add:**
  - Pages read or linked during this workflow that are missing from the index and have a Category of NPC, Place, Organisation, House, PC, or Item.
  - New entity pages, after creation.
  - The new `Session NN - summary` page, after stage 5, in the navigation table.
  - `Session NN` pages and new Arc pages, when read or created, in the navigation table.
- **How:** include the exact title, canonical Notion link, and category (or use, for the navigation table). Use the page's `Category` property value. Check for duplicates first. Insert each row alphabetically within its table, or in session order in the navigation table.
- Do not search the database for missing pages. Add only pages met during this workflow.
- If this file cannot be written, list the proposed rows in the completion report.

## Linking rules


- **Normal session processing:** link every clear reference to a page in the blocks you add or edit, and in all of any page you create. Do not link in other blocks of existing pages.
- **Link format:** hyperlinks only, written `[visible text](canonical Notion URL)`. Never a Notion mention (`<mention-page>` or `@`). Full rule: "Links: hyperlinks, never mentions" in `shared/notion-rules.md`. If the user asks for a "page mention", they mean this kind of hyperlink.
- **Link placement and default:** Link each clear page reference in the prose where it appears. Do not collect links under a separate “Related pages” heading. This applies automatically to every session-processing run, including every player-journal entry; do not wait for a separate linking request.
- **Full link audit:** only when the user requests link work. Link every clear reference to a page on the pages the user names.
- Match the context to the listed page; a similar name alone is not enough.
- Link named NPCs, PCs, Places, Organisations, Houses, Items, events, and campaign records when the page is clearly the intended reference.
- Preserve the text and formatting around each link. Do not add facts or change knowledge boundaries while adding links.
- On player-read pages, follow the linking limit in `shared/campaign-structure.md`, "Page visibility".
- If a page is missing from this list, search for it and check its parent as "Access" in `shared/notion-rules.md` describes before linking. When two pages could match, leave the text unlinked.
- Do not create a page solely to have something to link. Leave the text unlinked if no canonical page exists.
- Verify every link change using the safe link pass below.

## Safe link pass


- Start from a fresh read. Record the visible text and existing linked or mentioned ranges in each block you will edit.
- Resolve every clear candidate against the canonical index or a targeted page search, using context as well as the name. Plan all target ranges against the original visible text before editing.
- Make the planned ranges non-overlapping. If candidate labels overlap, choose the longest context-supported canonical label. If the choice is still ambiguous, leave the text unlinked. Do not add a link inside an existing link or mention.
- Apply the resolved ranges in one pass from the original text. If the editing tool requires separate range operations, apply them from right to left. Use each exact original substring as its display text; preserve all visible text, punctuation, spacing, capitalization, and surrounding formatting.
- After editing, fetch the blocks again. Confirm that their visible text exactly matches the baseline, every new link has a valid target to the intended canonical page and is a hyperlink, not a `<mention-...>` tag, and there are no malformed, nested, or overlapping links. Scan the same visible text for remaining clear, eligible unlinked references; ambiguous ones may remain plain.
- Do not move to the next journal until these checks pass. If a check fails, stop on the current journal and report the discrepancy. Do not retry blindly.

## Player characters

| PC profile | Player journal |
|---|---|
| [Estarossa](https://app.notion.com/p/33c22957adfb80339e0dcb6733030b21) | [Estarossa - Player Journal](https://app.notion.com/p/41722957adfb81a18a3fc7b04e514e20) |
| [Lia Wrenn](https://app.notion.com/p/30722957adfb800e884bdcda607c8ff1) | [Lia Wrenn - Player Journal](https://app.notion.com/p/41722957adfb814a90b1f2505fb67fbe) |
| [Saerith](https://app.notion.com/p/35322957adfb80efb076c503a5363ab8) | [Saerith - Player Journal](https://app.notion.com/p/41822957adfb8160bb8dd56ebc6f2ab0) |
| [Crubak](https://app.notion.com/p/30822957adfb80b691d7f4b1124b714b) | [Crubak - Player Journal](https://app.notion.com/p/41722957adfb819d9001e1432f764062) |
| [Sawney Loudhorn](https://app.notion.com/p/35422957adfb80598836d85fff9b18a6) | [Sawney - Player Journal](https://app.notion.com/p/41822957adfb81a7984dd447638ad316) |

## Campaign navigation and session records


Session pages follow `STRIKE - Campaign One > Arc XX > Session NN > Session NN - summary`. A `Session NN` page is the preparation page for that session. Use labels: Arc page, Session page (preparation), Session summary.
| Page | Use |
|---|---|
| [🧭 DM Hub – Under The Inn](https://app.notion.com/p/41622957adfb81c9a7d3cd316c7fdbc7) | Campaign overview |
| [DM Secrets & Behind the Screen](https://app.notion.com/p/41922957adfb81189f7ceb31f8772e74) | DM-only campaign records |
| [Campaign Ideas](https://app.notion.com/p/43522957adfb813b9f8dc02c0e5b6527) | DM-only planned direction and undecided ideas (not canon) |
| [STRIKE - Campaign One](https://app.notion.com/p/2f322957adfb8043944becd5ce15a3a1) | Campaign home |
| [Arc 01](https://app.notion.com/p/33b22957adfb801a9017f4be7c5c07a9) | Arc page |
| [Arc 02](https://app.notion.com/p/33f22957adfb80afb43eec3501f50b24) | Arc page |
| [Arc 03](https://app.notion.com/p/3b022957adfb80848bfdcc213f0f1c74) | Arc page |
| [Session 01-03 - summary](https://app.notion.com/p/40f22957adfb80998175ffc924fbee3c) | Session summary |
| [Session 04 - summary](https://app.notion.com/p/41322957adfb80338100cfefc9050bf0) | Session summary |
| [Session 05 - summary](https://app.notion.com/p/40f22957adfb80f184f9c3d62716857f) | Session summary |
| [Session 06 - summary](https://app.notion.com/p/40f22957adfb802e8b7afccb63062b8b) | Session summary |
| [Session 07 - summary](https://app.notion.com/p/41722957adfb8077a7acd2403ef32838) | Session summary |
| [Session 08 - summary](https://app.notion.com/p/41d22957adfb808c8a21ddb04998ac48) | Session summary |
| [Session 09](https://app.notion.com/p/41f22957adfb8194b293deef7b2752cf) | Session page (preparation) |
| [Session 09 - summary](https://app.notion.com/p/42522957adfb81958603ea62d49a13a7) | Session summary |
| [Session 10](https://app.notion.com/p/42522957adfb811ea0ebc04c85d0fe75) | Session page (preparation) |
| [Session 10 - summary](https://app.notion.com/p/42e22957adfb81f387dbd6db39da024e) | Session summary |
| [Session 11](https://app.notion.com/p/42e22957adfb816ca707f93ef3f09a93) | Session page (preparation) |
| [Session 11 - summary](https://app.notion.com/p/43422957adfb816a88d4f8c68a230ab2) | Session summary |
## Main Campaign Database pages

The following entries were read from the main Campaign Database. Link a page when it is clearly referenced and the "Linking rules" allow.
| Page | Category |

|---|---|
| [Abramas](https://app.notion.com/p/41722957adfb819585eae6994ea630c9) | NPC |
| [Adventurers’ Guild](https://app.notion.com/p/641fc9011550416c93068ef1216630bb) | Organisation |
| [Al-Harisun Tribe](https://app.notion.com/p/00c6be5de9ca4a379a5e52d64585a315) | Organisation |
| [Alaric Merrow](https://app.notion.com/p/1e822957adfb80b7b604c8c55546a6a1) | NPC |
| [Alaric’s Study](https://app.notion.com/p/1f622957adfb803a9534fbf17d3b8bd5) | Place |
| [Ascended Peak](https://app.notion.com/p/ec0e3b24b5e94a2891e0669acf2a2206) | Place |
| [Ashara’s Reach](https://app.notion.com/p/38322957adfb808185b0ee5dc2ca47dd) | Place |
| [Ashryn 'The Bold’](https://app.notion.com/p/e6870ac5a87048e093e38af6926e57d9) | NPC |
| [Bell tower](https://app.notion.com/p/7074968edcc7411782785be32eff24e5) | Place |
| [Book monster?](https://app.notion.com/p/0511d80b8d194f7f8d368573f9f579c8) | Uncategorised |
| [Bottomless tub bathhouse](https://app.notion.com/p/42e22957adfb81cbad31ca43e740f618) | Place |
| [Bren Tallow](https://app.notion.com/p/41422957adfb81bfb6b5ea9212ccad3b) | NPC |
| [Brenda Gorstag](https://app.notion.com/p/1e822957adfb802cb231f158f15e89d2) | NPC |
| [Bridge District](https://app.notion.com/p/ac6b39f36ea64a83b5068d6443ac5dcc) | Place |
| [Brother Halvek](https://app.notion.com/p/33f22957adfb8016b812cc8c0bf3d8eb) | NPC |
| [Brother Kesh](https://app.notion.com/p/41422957adfb811cb98fe09a458ead1a) | NPC |
| [Brother Merel](https://app.notion.com/p/1e822957adfb8078884ef9fb94fcbc56) | NPC |
| [Brother Merel’s Office](https://app.notion.com/p/20d22957adfb809292c4c906c3f12009) | Place |
| [Brother Tomas Rell](https://app.notion.com/p/41122957adfb80029b3ad340669053b0) | NPC |
| [Caelir Thornwake](https://app.notion.com/p/41422957adfb810886cbd71b06df0fdd) | NPC |
| [Captain Othelstan](https://app.notion.com/p/c395f49a9b9247a180502fc93746ce14) | NPC |
| [Cassandra](https://app.notion.com/p/41a22957adfb81e795a5d7e3bab81add) | NPC |
| [Celeste Underbough](https://app.notion.com/p/1e822957adfb80308d22c26359091c24) | NPC |
| [Celeste’s Chamber](https://app.notion.com/p/1f622957adfb807aac1df58029d967f2) | Place |
| [Chapel of Second Dusk](https://app.notion.com/p/1f622957adfb800a8ae7d458ae9342ab) | Place |
| [Cheeky Krakens](https://app.notion.com/p/90ad14fb7b0b4bbd87b741068e592bfd) | Uncategorised |
| [Commander Zanish Sorek](https://app.notion.com/p/c946347cf45e4a569c02a191f3f18acc) | NPC |
| [Consortium Hall](https://app.notion.com/p/41422957adfb817d8815fa6e29b6f61b) | Place |
| [Coral Beach](https://app.notion.com/p/4c89559efa9c4c5ab5d97a825cf50a5c) | Place |
| [Cranters](https://app.notion.com/p/41722957adfb814eb62bcca54e66468f) | Place |
| [Crubak](https://app.notion.com/p/30822957adfb80b691d7f4b1124b714b) | Uncategorised |
| [Currasa, The Red Dragonlord](https://app.notion.com/p/4a3e97fc65db4d158504ae50f4c77278) | NPC |
| [Dame Elowen Ashcrest](https://app.notion.com/p/41122957adfb80fcbefaca35ac40d762) | NPC |
| [Deep Thread Mine](https://app.notion.com/p/38122957adfb8031b715f40c79ca2144) | Place |
| [Deep Wood](https://app.notion.com/p/664748fa62674f35902752c8a88dda0d) | Place |
| [DM Nathan’s House Rules](https://app.notion.com/p/18622957adfb8061b44fd9c8d7a8afb3) | Uncategorised |
| [Dodger](https://app.notion.com/p/43422957adfb81919027f071324502dc) | NPC |
| [Dr. Selene Nahl](https://app.notion.com/p/478e623038bf4b979fcd6e0e29f02a40) | NPC |
| [Durnik](https://app.notion.com/p/41a22957adfb81cc835ad78b90b44549) | NPC |
| [Eiravel Grove](https://app.notion.com/p/35422957adfb8034a841d6f38f38cb2e) | Place |
| [Eldath](https://app.notion.com/p/5f7a5b93086e4d41961cff0807854d64) | Place |
| [Elder Aria](https://app.notion.com/p/fa06253a60a24433a6e3c7a7485a5425) | NPC |
| [Elder Kael](https://app.notion.com/p/f275a352c30640be9dc4c66464db59fb) | NPC |
| [Elder Malik](https://app.notion.com/p/3d2ecf2f8dee42259d617ba2e6e17e8b) | NPC |
| [Elder Nia](https://app.notion.com/p/5a76009f9e1f4299a638da055f4760ed) | NPC |
| [Ember Pens](https://app.notion.com/p/41422957adfb8123b78bcee38f11ddcd) | Place |
| [Eshbis ‘The Wise’](https://app.notion.com/p/1ba615a6a97f436b8ca80e4ba4f6453a) | NPC |
| [Eshbis' Eight](https://app.notion.com/p/41422957adfb8144b3cbf7f996922f7e) | Organisation |
| [Estarossa](https://app.notion.com/p/33c22957adfb80339e0dcb6733030b21) | PC |
| [Estarossa - Player Journal](https://app.notion.com/p/41722957adfb81a18a3fc7b04e514e20) | Uncategorised |
| [Execution hole](https://app.notion.com/p/16722957adfb817f8c32c17fb8f80df9) | Uncategorised |
| [Farid Vashir](https://app.notion.com/p/41422957adfb8146b71ad9133590f095) | NPC |
| [First Swamp War](https://app.notion.com/p/41422957adfb8167a0f2df66dbb4f72f) | Uncategorised |
| [Garrut Maplesaw](https://app.notion.com/p/9923bda051df4f36af94a751f7bc3189) | NPC |
| [Gerald](https://app.notion.com/p/41622957adfb81b6b779f8e340e23cf2) | NPC |
| [Geshan ‘The Great’](https://app.notion.com/p/22a96355b92943a899d01e09f0d7d72f) | NPC |
| [Gomer Three-Tooth](https://app.notion.com/p/699a9bc67dca498aa65894d491a596f9) | NPC |
| [Grand Hall](https://app.notion.com/p/41422957adfb81e49e92ffefc78c08e1) | Place |
| [Gruune, the Black Dragonlord](https://app.notion.com/p/4c8610b70e2f4775b7f7a4031f620f3b) | NPC |
| [Guild of the Bell (Dawn Bringers)](https://app.notion.com/p/41422957adfb81b7bb43df3620a7066c) | Organisation |
| [Happy Softpad](https://app.notion.com/p/77d1f257b47240d5a198ac05523d3e36) | NPC |
| [Harun Sorek](https://app.notion.com/p/41422957adfb81ee991aecee77bc11f7) | NPC |
| [Heartforge](https://app.notion.com/p/41422957adfb81ff8ac4f7d3ac34390d) | Place |
| [High Priest Amir](https://app.notion.com/p/bf24c12eab154be1b8ff930abc66d4ff) | NPC |
| [High Priest Vaelor](https://app.notion.com/p/dd22b53c572b4f558477b52613fa1012) | NPC |
| [House Nahl](https://app.notion.com/p/40f22957adfb80cba61df0b506111b0a) | House |
| [House Sorek](https://app.notion.com/p/40f22957adfb80da93a6f26d53d6c364) | House |
| [House Talren](https://app.notion.com/p/40f22957adfb80178d88eebc4bb8e93a) | House |
| [Ilyra Venn](https://app.notion.com/p/42522957adfb8182b6c1c1ed0511b06b) | NPC |
| [House Vashir](https://app.notion.com/p/40f22957adfb804e9c1bf13ccfa0e99d) | House |
| [Hullabeck](https://app.notion.com/p/31032631193f451aad940ebfb3b9a838) | Place |
| [Hunters’ Chapter](https://app.notion.com/p/05172501032045a8bda351a6b6d1a117) | Organisation |
| [Idea tattoos magic proof of what done](https://app.notion.com/p/18022957adfb81628983ee9b8c4451c4) | Uncategorised |
| [Idea: sand flows like ocean. Ships?](https://app.notion.com/p/16022957adfb81298e7cee526aefaea7) | Uncategorised |
| [Ironbark](https://app.notion.com/p/16a22957adfb81f68b3cef6a6b582632) | Uncategorised |
| [Janitors Office](https://app.notion.com/p/20c22957adfb801abd92c88f18ee6503) | Place |
| [Joric Sands](https://app.notion.com/p/41422957adfb81eaa7bdcb31c793bba8) | NPC |
| [Joric Talren](https://app.notion.com/p/41422957adfb8148a28df3e4fd27c1a0) | NPC |
| [Justicar Helena Marrow](https://app.notion.com/p/41122957adfb808abe14eeeab9010517) | NPC |
| [Kessa “Cap” Vorn](https://app.notion.com/p/41422957adfb8157b5e6c303c43c88d1) | NPC |
| [Kharzug-Dûm](https://app.notion.com/p/30822957adfb80d7a20dd61c24d96438) | Place |
| [Kharzug-Dûm Warbands](https://app.notion.com/p/41422957adfb81cca60ce125ba2f8e9a) | Organisation |
| [Kharzug-Dûm's Infrastructure and Defences](https://app.notion.com/p/41422957adfb8126825bc260251018cf) | Place |
| [Khufu and Khepri](https://app.notion.com/p/bd26abf0c35f4d74b4b94cbc9fab9224) | NPC |
| [Kia](https://app.notion.com/p/38022957adfb80829930d73384cccd21) | NPC |
| [Kitchen](https://app.notion.com/p/1f622957adfb80569578dbd9aab31b9e) | Place |
| [Lake Miwahfra](https://app.notion.com/p/40f22957adfb8068a24cf6636f7a105f) | Place |
| [Lia Wrenn](https://app.notion.com/p/30722957adfb800e884bdcda607c8ff1) | PC |
| [Lia Wrenn - Player Journal](https://app.notion.com/p/41722957adfb814a90b1f2505fb67fbe) | Uncategorised |
| [Library](https://app.notion.com/p/1f622957adfb8097ba50ca653031f82c) | Place |
| [Library of Judgement](https://app.notion.com/p/41122957adfb809bbb72d47269fb98e6) | Place |
| [Lirael Duskwhisper](https://app.notion.com/p/41422957adfb8138aac1df856a2a4e6f) | NPC |
| [Lord Commander Vayne](https://app.notion.com/p/41122957adfb80f69357ffd134093da3) | NPC |
| [Magic feeds on elderly](https://app.notion.com/p/4e60dcc21ba24ccf91c333d817f08a20) | Uncategorised |
| [Maintenance Tunnels](https://app.notion.com/p/1f622957adfb80baa112ccc2ad4be846) | Place |
| [Majoric Paladann Sr.](https://app.notion.com/p/81a7d999bf494923b687ee6ea6523cc5) | NPC |
| [Maxine “Money” Keenseeker](https://app.notion.com/p/41422957adfb819c8857e3f817c11430) | NPC |
| [Midnight city](https://app.notion.com/p/cd922116f2544231bf668999b22bbb40) | Uncategorised |
| [Military Chapter](https://app.notion.com/p/0f9f840691394d4fb045cefe7f045bbd) | Organisation |
| [Mina Vashir](https://app.notion.com/p/41422957adfb819db86adf9479384792) | NPC |
| [Mirdak Heavyhoof](https://app.notion.com/p/b17ed6c5cf9c4cf99ebd9bd1f890dc1c) | NPC |
| [Miwahfra](https://app.notion.com/p/eb0afa9b95c9428b940ea67681d610b8) | Place |
| [Mizora](https://app.notion.com/p/41622957adfb81458985ddccd18eb87c) | NPC |
| [Momed ‘The Powerful’](https://app.notion.com/p/767423d2efa9432ab3e87d76ecccc592) | NPC |
| [Mort Mine](https://app.notion.com/p/adcef1e98f12409c9bdc9e5b6aab8cb9) | Place |
| [Mortimer Kusp](https://app.notion.com/p/471eedd1c2f748208d96282b9a5941cb) | NPC |
| [Muvurrayt, the Blue Dragonlord](https://app.notion.com/p/8c8cdd099a7648ab8978b4e21e8aa3c5) | NPC |
| [Nami al-Taren](https://app.notion.com/p/66759e12431141f39b046cc288f5158a) | NPC |
| [New Terra](https://app.notion.com/p/68cf5625aa2b4a8fa215fcf78d3ffa53) | Place |
| [North Cove](https://app.notion.com/p/4ab673ab25884db69c42a4d7befebf42) | Place |
| [North Cove Militia](https://app.notion.com/p/41422957adfb81b98f2dfcc70791a880) | Organisation |
| [Northern Mountains](https://app.notion.com/p/67606d30da92405abcb8d97e92366600) | Place |
| [Obsidian Arena](https://app.notion.com/p/41422957adfb81ceb471d051476d51a0) | Place |
| [Obsidian Bay](https://app.notion.com/p/dfbd613529224ca197a1cfb4eeaadc69) | Place |
| [Oghma Library](https://app.notion.com/p/972cbb92d1de4affaa5c9ea1fad7afca) | Place |
| [Old Marrow](https://app.notion.com/p/43622957adfb8134a7bfdc2b19c52b54) | NPC |
| [Old Winch Garruk](https://app.notion.com/p/8b08a8a4a2fa4a69b4931ee6a6e45f84) | NPC |
| [Older = unstable magic](https://app.notion.com/p/16a22957adfb81ba873bee791d4a6484) | Uncategorised |
| [Ossa Kehl](https://app.notion.com/p/43622957adfb8120a144e80c2c5eecd2) | NPC |
| [Pink Island](https://app.notion.com/p/41422957adfb81f792ffdb7602c6fb09) | Place |
| [Port Mast](https://app.notion.com/p/ee5140ab32d647bface68acb38ae2f16) | Place |
| [Purr-had](https://app.notion.com/p/fdd04f642efa4d099ab1b17872ccb54b) | NPC |
| [Rea Ulbrinter](https://app.notion.com/p/38022957adfb80848639ca44ae769d7d) | NPC |
| [Red Basin](https://app.notion.com/p/3101520753aa47a7979e1fa3c9a3b542) | Place |
| [Retired Adventurer’s Lounge](https://app.notion.com/p/1f622957adfb80009d3ef65cf0c92d0f) | Place |
| [Ril Grudgebear, son of Zhevi Smallstorm](https://app.notion.com/p/1ed22957adfb807d876dd85b8c768a9d) | NPC |
| [Roran](https://app.notion.com/p/d79307b76af54c8eadaf3c9d945f810a) | NPC |
| [Rue “Dustbeard” Talren](https://app.notion.com/p/41422957adfb816ea801d8f1f1cdf6d4) | NPC |
| [Rulers’ Chapter](https://app.notion.com/p/e08685e156424405983301e5f0206b2c) | Organisation |
| [Sabra Lanternkeeper](https://app.notion.com/p/41422957adfb81758070c7b9452280bc) | NPC |
| [Saerith](https://app.notion.com/p/35322957adfb80efb076c503a5363ab8) | PC |
| [Saerith - Player Journal](https://app.notion.com/p/41822957adfb8160bb8dd56ebc6f2ab0) | Uncategorised |
| [Sahir](https://app.notion.com/p/41422957adfb81249c03ca6f0bb78387) | NPC |
| [Saltmarsh Village](https://app.notion.com/p/fbbe1a0549b34d038f9cfdfbfd7490e3) | Place |
| [Saltvein Ravine](https://app.notion.com/p/41422957adfb814594a8f7c136c07475) | Place |
| [Sanctuary](https://app.notion.com/p/fcab4e32db8a47f8a55bc34b2e309b73) | Place |
| [Sandstrider Tribe](https://app.notion.com/p/bf091c50ca3f4ae38afc1685660850dc) | Organisation |
| [Sawney Loudhorn](https://app.notion.com/p/35422957adfb80598836d85fff9b18a6) | PC |
| [Sawney - Player Journal](https://app.notion.com/p/41822957adfb81a7984dd447638ad316) | Uncategorised |
| [Saxi Zion](https://app.notion.com/p/88e7dc54910b43e39f3c9fadf7c96ecb) | NPC |
| [Scribble Hardback](https://app.notion.com/p/098eb0082c0748c7a93396fc2a61d86e) | NPC |
| [Second Swamp War](https://app.notion.com/p/41422957adfb819aa8bbce2cd19e2e73) | Uncategorised |
| [Serakh](https://app.notion.com/p/33f22957adfb80f09186e94ad019a798) | NPC |
| [Seraphel](https://app.notion.com/p/63d1bb0a62514f889bffff680a2704d1) | Uncategorised |
| [Shess](https://app.notion.com/p/35122957adfb8006a0c9f3c52477a963) | NPC |
| [Silent Hope](https://app.notion.com/p/41422957adfb814f9a4bcbd0c4e84e88) | Organisation |
| [Silent Mirage Tribe](https://app.notion.com/p/b59f5bbfd201436388ecbfcb445dbbb4) | Organisation |
| [Silver Crescent Scrolls](https://app.notion.com/p/41a22957adfb81d0bfb8cedb7ebd5f05) | Place |
| [Sir Garrick Stonehand](https://app.notion.com/p/41122957adfb8027ab80d7c40d287a7c) | NPC |
| [Sister Mirelle](https://app.notion.com/p/41122957adfb80bfb57bccca2a2dcaff) | NPC |
| [Slide](https://app.notion.com/p/d90b8d6aa6874950b61c50506addc061) | NPC |
| [Steam Wells](https://app.notion.com/p/41422957adfb81a2af30cff644643e36) | Place |
| [Stonewell](https://app.notion.com/p/41d22957adfb81cfbc29c0253d05a1bd) | Place |
| [Subterranean Engine Room](https://app.notion.com/p/1f622957adfb80f1bf74dd71cde074e1) | Place |
| [Sundry’s Magical-ish Goods](https://app.notion.com/p/42e22957adfb8174a068c66a7b8a54fa) | Place |
| [Sunfire Tribe](https://app.notion.com/p/7903edeb1baf4bfc80cb90ae41597d97) | Organisation |
| [Tamsin](https://app.notion.com/p/43622957adfb815e9ecec2a8482c434a) | NPC |
| [Thaelion Vireth](https://app.notion.com/p/41422957adfb814284dfedc88fbcdb3d) | NPC |
| [The Arbiter of the Empty Throne](https://app.notion.com/p/a6a5c00a1fe54c2e96358421b43bbd53) | NPC |
| [The Ascendant Keep](https://app.notion.com/p/40f22957adfb80659e99c118270ff6d9) | Place |
| [The Ashey North](https://app.notion.com/p/392bb06c881c49dca96cc38d9b7f3a64) | Place |
| [The Azure Legion](https://app.notion.com/p/40f22957adfb80e9a64bdd35c92c48a4) | Organisation |
| [The Bastion of the Silver Oath](https://app.notion.com/p/3b222957adfb803f8de5f8938fbf73b3) | Place |
| [The Black Invasion](https://app.notion.com/p/41422957adfb8166bc16d08b9e4c293c) | Uncategorised |
| [The Blue Lantern](https://app.notion.com/p/41422957adfb810686efc8189226e7f7) | Place |
| [The City Centre](https://app.notion.com/p/bebd6fe363994960bece6e008e6a9aed) | Place |
| [The Crown Inn](https://app.notion.com/p/7554bb74a1404da4ba8135e27ce27970) | Place |
| [The Dining Hall](https://app.notion.com/p/1f622957adfb800e9ccbc0d11bd13ef1) | Place |
| [The Dragon's Roost](https://app.notion.com/p/41422957adfb8153bbe5c1349e6df19c) | Place |
| [The Drift Clinic](https://app.notion.com/p/41422957adfb81f8a7d0de8d4765e1a8) | Place |
| [The Fantastic Minstral](https://app.notion.com/p/41722957adfb8183b656e4e9255e36d6) | NPC |
| [The Grand Entrance](https://app.notion.com/p/1f622957adfb80ac8269e8120f64d3fa) | Place |
| [The Green Death](https://app.notion.com/p/41422957adfb81bd8a5bf03d0f77f7f4) | Uncategorised |
| [The Hall of Oaths](https://app.notion.com/p/41122957adfb80ef8efffc152d6bfbed) | Place |
| [The Hall of Rejuvenating Light](https://app.notion.com/p/40f22957adfb803b87d3ebb012a27599) | Place |
| [The Hall of Tribute](https://app.notion.com/p/40f22957adfb8040834dd6b16b8fc9a8) | Place |
| [The Kaleidoscope Market](https://app.notion.com/p/40f22957adfb802a88fae0a5b18469ec) | Place |
| [The Labyrinth of Shadows](https://app.notion.com/p/41422957adfb8127ba26f212fa735b54) | Place |
| [The Legend of Zephyr, the Desert Guardian](https://app.notion.com/p/0bb1902965ec458393edcd0993b4d0c1) | NPC |
| [The Market District](https://app.notion.com/p/0e3bce81977340958e876db632a8be3e) | Place |
| [The Mirage Oasis](https://app.notion.com/p/41422957adfb8194ac12c8a2e76d6ffd) | Place |
| [The Nest](https://app.notion.com/p/f5cb17238ca640fdba3e33467db916a0) | Place |
| [The Nomadic Citadel](https://app.notion.com/p/558a22eec90b487cab37c0b58f168161) | Place |
| [The North Dock](https://app.notion.com/p/ceb9f41c5813408898a708cdc55ae2bd) | Place |
| [The Quiet Voice](https://app.notion.com/p/43622957adfb81849e5dd743bb6afe62) | NPC |
| [The Relocation](https://app.notion.com/p/24eb56e4e75f4ed18e4a498d07e72004) | Uncategorised |
| [The Saltseers](https://app.notion.com/p/41422957adfb81d98054f948d73f67e1) | Organisation |
| [The Sandswept Ruins](https://app.notion.com/p/41422957adfb8176b60aedefdec0c63b) | Place |
| [The Second Dusk](https://app.notion.com/p/33c22957adfb80219cf9ff8bb9af60d1) | Uncategorised |
| [The Shard Wastes](https://app.notion.com/p/bd969a37f3f44ba8b593e266eabf38be) | Place |
| [The Shrine of Endurance](https://app.notion.com/p/41422957adfb814aa525e4d9aa782f27) | Place |
| [The Sunfire Forge](https://app.notion.com/p/41422957adfb81a88ba2f635d00d8923) | Place |
| [The Veiled Hand](https://app.notion.com/p/41422957adfb81d18e77fd26b8005f06) | Organisation |
| [The Veiled Library](https://app.notion.com/p/40f22957adfb8079b904dd6fcab80860) | Place |
| [The Water Wall](https://app.notion.com/p/41422957adfb8142afb7dca11ece31e4) | Place |
| [The Weaver](https://app.notion.com/p/38022957adfb80d88b61ec8443ef5023) | NPC |
| [The Winding Pick](https://app.notion.com/p/41422957adfb81adb415dad628c3aff3) | Place |
| [The Wound](https://app.notion.com/p/41422957adfb81f99e57d60f46b31521) | Place |
| [Thorgar Stonegut](https://app.notion.com/p/1e822957adfb803cb224eff07941ea59) | NPC |
| [Thragh Bellowsong](https://app.notion.com/p/35422957adfb8076909cc9f16b1e0a0a) | NPC |
| [Tib](https://app.notion.com/p/6e08b15afd784321a11a6317b81e8d1e) | NPC |
| [Tibbin “Tibs” Feldtumble](https://app.notion.com/p/1e822957adfb80ebbd75c0a469ea2989) | NPC |
| [Toman Voss](https://app.notion.com/p/41422957adfb81cd8cd5ee04a8349d07) | NPC |
| [Tovin Reed](https://app.notion.com/p/41422957adfb81efa317ebccc420abeb) | NPC |
| [Traders’ Chapter](https://app.notion.com/p/3b430348b182456d8bb3255efed841a5) | Organisation |
| [Tunstead](https://app.notion.com/p/0f6fe9386dd044eebcca4c521714d8b7) | Place |
| [Unidentified Lich (Roran's Patron)](https://app.notion.com/p/1930c98d9a2b4fae8e51b8dd11fcf1ac) | NPC |
| [Utreag 'The Builder’](https://app.notion.com/p/91f0083aa06b4e72ab3f1a5033d20240) | NPC |
| [Uxis 'The Blind’](https://app.notion.com/p/6d601dbe16bd4c0e89379192147807ba) | NPC |
| [Varric Sorek](https://app.notion.com/p/87ec05dd9a7f4eb29dcd5859ef324433) | NPC |
| [Varruk of the Yew](https://app.notion.com/p/30822957adfb805dad5cd55b8d3d0394) | NPC |
| [Veskri the Ledger-Master](https://app.notion.com/p/8481503513e94393a014951b6e10c94e) | NPC |
| [Vlad Ulbrinter](https://app.notion.com/p/38022957adfb809ebc54f97ffd583ef8) | NPC |
| [Warlord Graxuun the Ember-Tusk](https://app.notion.com/p/30822957adfb801aa447da3426182a21) | NPC |
| [Watch of the North](https://app.notion.com/p/41422957adfb819e8c94d7cd43e0aef5) | Place |
| [Whispering Breeze](https://app.notion.com/p/1e822957adfb807396dfc4135691363b) | NPC |
| [Willem da Friend](https://app.notion.com/p/adfc12c6f0f44e4fae00a66f73ffcf86) | NPC |
| [Wind in mountains plays song keeps something asleep](https://app.notion.com/p/29811effcee441dfa3daabb6a9cc47e7) | Uncategorised |
| [Workers’ Chapter](https://app.notion.com/p/39f343f6a1274b47b9c402f995666f10) | Organisation |
| [Xalvyn Shortspell](https://app.notion.com/p/41e22957adfb81a1aa04e607186e397b) | NPC |
| [Yara Nahl](https://app.notion.com/p/41422957adfb819794beffe00044477a) | NPC |
| [Yeerks](https://app.notion.com/p/b25789017cee4212b9608a0ed62dcefc) | Uncategorised |
| [Yrvi, the Green Dragonlord](https://app.notion.com/p/b0e7391966974e7892ae9573d14b4602) | NPC |
| [Yulis Black](https://app.notion.com/p/f0dc41ec84ee4b489188a51f4f05e2c6) | NPC |
| [Zaálder Féir](https://app.notion.com/p/dd69e6de960845e082b89c705e63fcde) | NPC |
| [Zephyr's Rest](https://app.notion.com/p/0846b53249da4fa18cd0ed63c2894234) | Place |
| [Zhevi Smallstorm](https://app.notion.com/p/1ed22957adfb8021a1caf8f32e353a7b) | NPC |
| [Zion Farm](https://app.notion.com/p/9dc21eb15a394cccba1ec6402ebdc1e2) | Place |
| [“Lucky” Hesh](https://app.notion.com/p/41422957adfb81ccb410ee5f38654f96) | NPC |