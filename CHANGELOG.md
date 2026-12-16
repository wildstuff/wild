# Changelog

What changed in Wild, release by release, written for the people who use it.
The newest release comes first.

Each entry ends with a *Where* line: the tool, command, place in the app or
sentence to look for. Tool names are the ones an assistant connected to Wild
sees in its tool list.

## 0.5.0-rc.38 — 2026-12-16

### Chat & assistant

- **Fixed — a tool search that comes up empty while the tool list is still loading now says so.** The assistant used to read an empty answer during start-up or a refresh as "no such tool" and could tell you a tool did not exist. It now says the list is still loading and looks again in a moment. This holds for the bare edition; the standard edition follows in a later release.
  *Where:* the assistant's own tool search, shortly after a tribe starts or its tools change.

### Your data & models

- **Fixed — a held import is checked for changes at the moment it writes, not only just before.** When you said yes to a held import, a record someone else changed in the instant between the check and the write could be overwritten. The store now compares each record as it writes it: if one changed since the chief asked, nothing of the import lands and the record stays as the other person left it. One exception for now: if the same import also holds a record the store refuses for its content, the changed record is set aside with it instead of stopping the whole import — it is still never overwritten (a fix is tracked). Everything else about the yes is as before — a record the store refuses for its content is still set aside for you to look at while the rest lands, and the message you see when the yes fails is still the general one (a clearer sentence is tracked separately).
  *Where:* the yes on a held import of records a chief prepared.
- **Fixed — removing an import that other records still point at is refused, also for records you are not shown.** The refusal used to count only what the person could see, so a take-back by someone who could not see a referrer could leave it pointing at nothing. It now judges every record and says "and records you are not shown", without a count.
  *Where:* removing an import or taking back a sample's contribution, in the dashboard and in `wild`.
- **Fixed — while a tribe's data is being read in again, every door says so instead of "did not answer".** The chat, the REST door, the tool door and the customer chat now say "The data of Tribe … is being read in again. Please ask again in a few minutes.", with how far it is, and ask the caller to retry after a short wait. No fault is filed for it, and a customer is only asked to try again in a few minutes.
  *Where:* the chat reply, REST answers (a wait of 15 to 300 seconds is suggested), the tool results the Elder reads, and customer chats.
- **Fixed — a process step that reads a record after the source's extract and ingest is refused when you declare it.** Steps like "create the case" placed behind "store the found records" used to be accepted and then failed on the first document with "a required value was not provided". The declaration now says the records are already stored at that point and the step can be left out.
  *Where:* declaring a document source's process in the Elder dialogue or with the declare tools.
- **Fixed — a founding is no longer offered while a record's key is only a guess.** The status read, the staging of the founding card and the operator's yes now all hold on the same open question. Once the identity question is answered in the chat, the next step says so instead of pointing at an empty inbox.
  *Where:* the founding status read (`tribe_founding_status`) and `tribe_create` when a record type's key is only guessed.

## 0.5.0-rc.37 — 2026-12-16

### Before you update

- **Changed — Going back to 0.5.0-rc.36 takes the backup from the update.** This release carries your data up to a newer storage format the first time it opens it, and 0.5.0-rc.36 does not read that format. Nothing has to be migrated by hand, and Wild backs up the whole profile at the first start of the new version. To go back, put the older Wild in place and restore that backup into a fresh profile; swapping the program back alone is not enough.
  *Where:* the line "Backed up the whole profile before this update: …" at the first start; `wild upgrade` lists the backups; `wild profile restore`.

### Chat & assistant

- **Fixed — An answer that was cut off says what really happened.** When Wild broke off a model that had already written some text, the note under it said the model "thought for so long", or that the answer "did not come through" although text had reached you. The note now says the model wrote for so long and that what it wrote so far is above; a cut while the model was silent keeps its wording. A scheduled order cut the same way says so in its cause line, without pointing at text "above" that an order never shows, and still tries again on its own.
  *Where:* the note under a chat answer that was cut off, also in `wild chat`; the cause line of an order that was cut off; in all four languages.
- **Fixed — A follow-up that could not start, or a message that could not be delivered, is no longer lost.** A follow-up set up to start when a task finishes was silently skipped when it could not start at that moment. It is now tried again a few times, without starting it twice, and if it still does not start, your inbox says which follow-up did not run so you can start it by hand. A second loss on the same channel or follow-up used to replace the first one's inbox entry before you had read it; each lost message and each follow-up that did not start now has an entry of its own, which stays until you acknowledge it, naming the tribe, the follow-up and the task it was meant to follow.
  *Where:* the inbox in the app, for example "In tribe acme, the follow-up “notify” set up to start when the task on invoice/INV-1 finished did not start".
- **Fixed — A verb, read or rule you just made is found on the next question, and a search never waits for the tool list to rebuild.** The list of what the assistant can do was rebuilt only when somebody searched it, so a search after a change sat waiting, and a search that came too early could say a tool did not exist. The list is now rebuilt as soon as something changes, and while it is being rebuilt a search answers at once and says so instead of saying "there is no such tool".
  *Where:* asking the assistant "is there a way to …" in any chat; `elder_tool_search` through a connected assistant.
- **Fixed — An order that belongs to a different area is no longer filed into the tribe you are in.** When you ask the Elder for something that has nothing in common with what a tribe already keeps — a property management in a furniture workshop — it first asks you one question: should this become a tribe of its own, or really go into this one? Nothing is set up until you answer.
  *Where:* ordering a change to a running tribe through the Elder.
- **Fixed — What you said early in a long chat still counts as said.** After about a dozen turns the assistant condenses the oldest ones, and from then on it could no longer use your own earlier words — for example the folder you named at the start — to confirm a step on your behalf. Every turn you typed now stays on record as yours, however long the chat gets.
  *Where:* any chat in the app; a connected assistant quoting your words back as what you said.
- **Fixed — Cards, refusals and failed actions read in your language and plain words.** When you said yes and the action then failed, the answer started with an English sentence naming an internal tool; it now says in your language that the decision was released and the action was not carried out. A proposal's heading, the "previously answered" line and the notes on a card that closes itself came out in English, and a fault about a text search or a folder source named an internal id or a hash; it now says "die Textsuche" or "eine Ordner-Quelle", and the tribe is named by its title. When the assistant stopped after the same refusal came back again and again, its stop line, and the card asking for your yes on a change to something that already exists, could quote the engine's English sentence; both now say it in your language, or quote nothing when no such sentence exists.
  *Where:* the answer after a yes in any chat or in the inbox; the inbox, the decision cards and the proposals the Elder shows; the assistant's stop line after repeated refusals.
- **Fixed — An outside assistant's reason for a change that waits for an identity question is no longer lost.** When an assistant connected from outside proposed a new type whose identity Wild had to ask about, the decision record written after your yes held none of the assistant's words. The reason now travels with the waiting change and is recorded as the caller's words.
  *Where:* the decision record of a type declared by an outside assistant, after the identity question is answered.
- **Fixed — A refused folder now says why.** When you named a folder Wild can't read from (its own data, your whole computer, your home folder, a hidden folder in home, or a system folder), the answer was always "I only have a name". It now names the real reason, and a bare `~` counts as your home folder like `~/`.
  *Where:* adding a folder in a chat; `wild chat`.
- **New — The Elder can leave out what you said you don't want.** When you tell the Elder that something is not needed (for example "eine Datei gibt es nicht, ich trage selbst ein"), it can now record that as a decline with your sentence as the reason, instead of building it anyway. It answers in one sentence: „Verstanden, das lasse ich weg: …“.
  *Where:* the chat with the Elder, when you say that a part of the model or a source is not wanted.
- **Fixed — The assistant no longer tells you "not set by the operator yet" or names tools in its notifications.** An empty mission is now left out of what the assistant reads, and the note that closes a released action is told to say what you can do, without tool, component or field names.
  *Where:* the notification the assistant sends in your chat after an action you released.
- **New — ask the Elder which tribe takes the memory.** "Welcher Tribe braucht den Speicher?" now gets a real answer: the Elder lists each tribe's building blocks and data cache, largest first, beside what Wild takes in total, and says plainly that the rest is shared by all tribes and can't be split per tribe.
  *Where:* the Elder chat, on questions about memory.

### Working through a connected assistant (MCP)

- **Fixed — A closed `wild mcp` session no longer stays in the daemon.** When a client of the command-line MCP door went away, its session kept its bus connection and subscription until the daemon restarted, so a long-running daemon slowly grew. A closed session now ends and lets go of everything it held.
  *Where:* the daemon's memory over days of `wild mcp` use.
- **Fixed — A connected assistant links your records instead of typing their names in.** An assistant that set up a model often stored an invoice's customer as plain text, so the invoice and the customer stood unconnected and questions across them found nothing. Wild now tells it, from the start, that such a field is a link between the two.
  *Where:* any assistant connected to Wild over MCP, when it sets up or changes a model with `ddd_declare_aggregate`.
- **Fixed — A connected assistant brings your data in through a source, not through an effect.** An assistant asked to take data in could reach for an effect, a step that asks an outside system to act and brings no data in. Wild now tells it that data enters only through a source: a connector such as a folder or a mailbox, or a program of your own built with wild-kit.
  *Where:* any assistant connected to Wild over MCP, when it reads the "Bring data in" manual or declares an effect with `ddd_declare_effect`.
- **Fixed — The first message after a start no longer waits while every skill is prepared.** The skills a message is matched against are now prepared in the background, when the daemon starts and when a skill is changed; a message only prepares its own words. Until the background work is done — about half a minute after a start — a message is matched by keyword instead, and nothing is shown for it: the reply looks the same.
  *Where:* the first chat turn after starting `wild`, and the turn after a skill was edited.
- **New — A tribe's status and vitals carry its memory.** The `memory` part names what the tribe's building blocks and data cache take, Wild's total, and the sentence that the rest is shared and can't be split per tribe.
  *Where:* `tribe_status`; `GET /api/v1/tribes/{tribe}/vitals`.
- **Fixed — pressing "new tribe" or "into this tribe" on an order that fits nothing in the tribe now works.** The press was refused as an unknown argument, and the assistant was locked out while the question stood. "Into this tribe" now goes on to file the order; "new tribe" files nothing and points to starting the new tribe in its own conversation.
  *Where:* the question under an order whose subject is not in the tribe, in chat and through a connected assistant.

### Your data & models

- **Changed — A borrowed type is named by the lender's label.** When a borrowed record is gone, hidden on a read, or cannot be shown, the answer read "… (kunde)", the type's internal name; it now uses the lending tribe's own word for it, "… (Kunde)", as the type is shown everywhere else. A lender that gives the type no label, and a record hidden when the type is described, still read by the internal name.
  *Where:* the answers to a list or lookup of a borrowed type, on a page, in the app and in `wild` reads.
- **Fixed — Every failed document gets its own entry in "needs attention".** A document that had already failed by the time a single import finished was counted but got no entry, and when several documents of one import failed, they shared one entry that named only the document that finished last. Each failed document now gets exactly one entry, named by its file, whatever order the documents finish in.
  *Where:* Needs attention, after an import of documents.
- **Fixed — "the file brings the parent along" is offered only when it would work.** When a source's reference has no feed, that way out used to be offered even where the change would be refused afterwards. It is now offered only if the change, with the missing link to the parent laid in the same step, holds; otherwise only "as plain text" is offered. A model refused for a missing link now says "„X“ zeigt noch nicht auf „Y“" instead of the unfed-reference sentence, and a refused call that was wrapped by another layer still reaches the operator in its own words.
  *Where:* the card that asks how a source's reference is fed, and the answer to a refused model change.
- **Fixed — A process that files extracted records one by one is stopped when you set it up, not when a document arrives.** After a document is extracted, what a process step holds is the whole extraction, with the records inside it, so a step that stored or looked up a single record there failed on every document. Wild now refuses such a process as soon as it is declared, says which step is affected and what to do instead, and a document that still reaches such a step names that step in its message.
  *Where:* the model's processes, when you declare or change one that runs after an extraction.
- **Fixed — A paused tribe no longer answers another tribe's read of the types it lends.** After you paused a tribe, a tribe borrowing its types kept seeing its records. Now the borrower is told that the lender cannot answer right now, and sees the records again once you resume it.
  *Where:* Any list or lookup of a borrowed type, while its lending tribe is paused.
- **Fixed — The "Vor deinem Ja" proof block of a chat reply no longer grows with a long value.** A long record key, fault, cause or flow name made the block, and with it the reply, run past its size bound and be served cut. Each shown value is now cut at a set length and ends in "…".
  *Where:* the proof block Elder shows before a change is confirmed, in chat.
- **Fixed — The "needs attention" entry for read-only data no longer closes by itself.** A document that failed because the tribe's data was read-only filed an entry that closed again within a second, while the data was still read-only. It now stays open until the data takes changes again, and only then are the refused documents read once more.
  *Where:* "needs attention" and the source's status, for a `store-read-only` refusal.
- **Fixed — A source is read when you said, not when the Elder guessed.** When you described a source without saying when it should be read, the Elder sometimes picked a time itself (say, every hour), stored it, and showed it on the card as if it were yours. Now a time is only stored when your own words name it. Without them, the default holds — a folder reads each new file as it arrives — and the Elder tells you that as an assumption and asks whether you want another time. Your yes on the card confirms what it shows.
  *Where:* the card for a new source in the chat; founding a tribe or changing its model with the Elder.
- **Changed — Asking for a record by a number nobody holds now says so in words.** The record doors answer "no record with the number `R-2025-17`", and a number that names more than one record says so and asks which one is meant, instead of picking one.
  *Where:* the Elder's record reads, its record history and its update and delete steps.
- **Fixed — A record whose type is keyed by several fields is named by all of them, even when one is marked as its title.** The first-read card showed only the title field (for example the issue alone) instead of apartment, issue and date. The title field now comes first, followed by the other key parts.
  *Where:* The first-read card in the Inbox.
- **Fixed — A step the assistant got slightly wrong can be sent again corrected.** When a declaration was refused for a mistake the assistant can fix itself (for example, it was told to quote you verbatim and then did), the rest of the turn held that step shut ("already refused"), so the corrected call never ran and a founding could stall. Now only a refusal that waits on your decision holds the step.
  *Where:* the Elder's chat turn, when it declares your sources, records and the tribe.
- **Fixed — A refused package install now speaks plain words.** Types left over from a refused install carry one sentence saying where they came from and that they return when the package is installed. A refused borrow is named by its type and lender ("`lead` — borrowing it from `crm` was refused"). The install preview now says a borrow from a missing lender cannot go through, matching what the install does.
  *Where:* `wild data type ls`, the dashboard type list and the install preview.
- **Changed — Re-reading a source after a model change previews the rows the new model would refuse.** When a change adds a required field, a rule set to refuse, or a new decimal or text field, the preview before re-reading a source used to say it could not tell which rows would be held back. It now judges every row by the changed model and names the ones it would refuse; only a change of what identifies a record is still left unjudged.
  *Where:* the preview shown before a source is re-read after a model change, in chat or through a connected assistant (`intake_reprocess`).
- **Fixed — A rule that compares a field with `null` is refused when it is written, and the refusal says what to write.** A rule such as `mietobjekt != null` can never hold — a comparison with null is never true — so it used to be accepted and then refuse every record. It now reads "… compares with `null` using `!=`, which is never true — write `mietobjekt is not null`." (`is null` for an empty field).
  *Where:* a business rule (invariant) on an aggregate, when it is declared in a domain model.
- **Changed — A similarity search on a borrowed type that the lender's privacy marks refuse now says why.** A search by meaning, by nearest records, or by words and meaning together on a type borrowed from another tribe was already refused when the lender's marks kept a field from the caller's model. Nothing leaked. But the refusal read "`kunde` has no field `name`", and a combined search was refused only after the lender had run it. Now every one of these searches is refused before the lender is asked, with a message that names the search, the lender's marked field and its mark (for example "on-prem-only"). Marks your tribe set on a field of the same name do not change the answer — the lender's marks decide.
  *Where:* searches on a borrowed type, in the dashboard, in chat and through a connected assistant.
- **Fixed — Naming a source for a type the founding card says nothing feeds now answers that row.** While the card waited for your yes, the source was refused as a change to a locked draft. It now lands, the card is shown again without that row, and the source is on it.
  *Where:* founding a tribe from a chat or an MCP client.
- **Fixed — A refused change at a waiting founding card names the open rows in your language.** The rows were listed in English inside a German sentence.
  *Where:* the Elder's and MCP clients' answer when the draft is locked by a waiting card.
- **Fixed — A staged flow, process or source card is out of date once another one took its name.** Accepting such a card now says the change is out of date and asks you to propose it again, instead of refusing with a technical collision message. Cards staged before this update read as out of date once and need proposing again.
  *Where:* accepting a staged change in chat and in the dashboard.
- **Fixed — A staged proof is shown to the Elder in full.** The proof of a new or changed process (the new and the "Bisher" values of every step) was cut after 8 KiB, so the question that asks your yes could be missing; it now arrives whole.
  *Where:* the proof an Elder reads after declaring or editing a process.
- **Fixed — A start after an unclean stop no longer reads the whole history to find the marks a lake holds.** The start read the log from its first event and threw that work away, so it took as long as the lake was old. It now reads only what came after the last saved state.
  *Where:* the start of a tribe's data lake after the daemon was killed or lost power.
- **Fixed — Turning a stored field into a computed one on a type that already holds records is refused up front.** The change used to land in the model and then fail in the store, leaving later changes stuck behind it. It now says how many records the type holds and suggests adding the computed field under a new name. A type with no records still asks for your yes and takes the change.
  *Where:* declaring a type or field through the Elder, in the dashboard and in `wild`.
- **New — Every successful lender lookup of a borrowed page leaves one INFO line in the daemon log.** The line (category `data.borrow.resolved`) names the borrowing tribe, the lender, the type and how many keys the call carried, so the calls a page costs can be counted.
  *Where:* the daemon log, and `wild watch` where it follows the log.
- **Fixed — A tribe name that is not an id now says which id to use.** Asking for a tribe named "Kontoeingänge" answers with `kontoeingaenge` and points the display name to `title`, instead of only stating the rule.
  *Where:* founding a tribe through the Elder.
- **Fixed — A tribe's data opens while root's is still being rebuilt.** After an unclean stop, root's data can take a long time to reopen, and until now no other tribe's data opened in the meantime — tribes failed to start. Each tribe now opens its own data straight away; only a read of shared data waits for root, and if root is still being rebuilt it says so instead of answering with half the data.
  *Where:* starting tribes after an unclean stop; `wild chat`.
- **Fixed — A tribe whose data is reopening keeps answering.** Right after a tribe started, or while a changed model was being applied, the tribe's data was briefly closed and reopened, and a question asked in that moment was answered "this tribe is closed" although it was running. Reading now goes on through the reopen; only a reopen that cannot open the data again still says the tribe is closed. Changing records in that same moment is still refused with "this tribe is closed", as before — try again a moment later.
  *Where:* chat and every tool that reads a tribe's records, just after start-up or a model change.
- **Fixed — A key part declared without "required" is accepted and stored as required.** The model refused the record's key part later, and the assistant could not repair it. Now the part of a record's key is marked required when the record is declared, and the answer says so in one sentence, even if the part was declared as optional.
  *Where:* declaring a record type in the model.
- **Fixed — A tribe order released by the button no longer stalls on quotes the build was never allowed to make.** The build now sees a list of your own words it may quote and treats everything else in its brief as the host's proposal, so its declarations no longer get refused as "not heard" and land in the Inbox only when no word of yours fits.
  *Where:* Orders, after you release an order with the button.
- **Fixed — An order can remove a rule an order added to one of your record types.** An order that had added a rule to a record type you decided, and then needed to take the rule back, was stopped: the rule was read as yours because the record type is. A rule an order added is now an order's to remove. Changing it, or removing a part you added or that came with your record type, still needs your say: the order must ask for it. A rule you decided in your conversation is still never removed by an order that does not ask for it. A change your yes released for an order is no longer read as one you decided yourself.
  *Where:* an order working on its own, and Elder's chat when the order reports back.
- **Changed — A text that is too long to index now shows up as a fault.** A text the embedding service refuses stays unsearchable, and until now Wild only wrote that to its log. It now appears once, where you read faults, naming the text and saying it stays unsearchable until it is split.
  *Where:* the faults list, when a text is too long for search by meaning.
- **Changed — Indexing text for search follows the limit your embedding service reports.** Wild used to send texts to the embedding service in fixed groups of four. When the service reports that it takes fewer at a time, Wild now sends groups of that size, so a small service is no longer overloaded.
  *Where:* any search by meaning, when the embedding service reports a smaller input limit than four.
- **Fixed — An update no longer files "type edited" notices for types you never edited.** A profile created by an early release candidate could hold a built-in type's definition in a different layout than Wild had last written, and Wild read that as your own edit: it filed a notice in the inbox and stopped applying later releases' changes to that type. Wild now compares the type itself, not its layout, so those definitions are recognised as Wild's own and update normally, and a profile already in this state repairs itself the next time Wild writes the type, with no action from you. A real change you make still counts as yours.
  *Where:* the inbox; the type definitions of the root tribe.
- **Fixed — Without an embedding model, the daemon stops refusing its own search index every half minute.** When no embedding model was running, Wild kept trying to set up search by meaning on its own index and logged a refusal every 30 seconds. The index is now set up for keyword search once and stays quiet, and search by meaning switches on by itself, without a restart, as soon as an embedding model comes up.
  *Where:* the daemon log; `atlas_query` answers by keywords until an embedding model is running.
- **Fixed — A removal card, the brief and the flow diff name things by their label.** An action is called „die Aktion ‚Schritt protokollieren‘“, a link or field by its label, and never by a backticked key or a `_`-joined slug.
  *Where:* the confirmation card for removing a model element, the brief's questions, the flow-diff lines.
- **New — Retiring a record you lend says who still uses it.** When you retire a record of a type you lend to another tribe, the answer now adds, in your language, for example, "still used by 3 campaigns in the SEO tribe", plus a reminder that personal data stays where they keep a copy. The retire always goes through. Only the count, the type and the tribe's name cross over, never their records. If a borrowing tribe cannot be counted, the answer says so instead of saying nobody. The type in the Atlas also lists the tribes that borrow it.
  *Where:* the answer to a delete in chat (MCP) and in `wild` data commands; the type's node in the Atlas.
- **Fixed — The Dashboard and the runtime now agree on whether a run closed in error.** The Dashboard kept its own, looser copy of the rule; a run that closed `errored` or `errored (cause)` reads as failed in both places, from one shared reading.
  *Where:* the run pills and failure marks in the Atlas, and the failed-runs highlight.
- **Fixed — Two catalog tools become findable by meaning.** `ddd_declare_aggregate` and `tribe_readiness` have manuals longer than the local embedder's 2048-token limit, so they were refused and stayed out of the meaning-based search. The local embedding adapter now clips an over-long text to its first 2048 tokens instead of refusing it, so both get a search vector; shorter texts are unchanged.
  *Where:* the catalog's tool search, after the next start.
- **Fixed — a refusal no longer cites a decision-record number.** When a model change, a package, a deploy or an app scaffold was refused, the message could carry a record number the operator cannot look up. Each refusal now says the same thing in plain words, and a check keeps a new one from bringing a number back.
  *Where:* the refusal text of a proposed or accepted model change, a package install, a deploy and an app scaffold, in the dashboard, in `wild` and in the chat.
- **Changed — a declaration whose parts do not fit together is refused in plain words.** The refusal used to speak of a "gate" and of "layers of the model". It now says that some parts of the declaration do not fit together, and that Elder works out which of them to change.
  *Where:* Elder's chat, when the data store refuses a declaration.
- **Fixed — when the chat changes something whose question is still waiting, the question is replaced instead of the change being refused.** If you said "make it daily" while the inbox still asked about a source, the chat answered "already asked" and the change was lost. The change now lands, the old card closes as replaced, and one new card shows the changed value — your yes confirms exactly that. Pressing the old card confirms nothing. Sending the very same declaration again is still answered "already asked".
  *Where:* the question cards in the inbox, and the chat's reply while a question waits.
- **Changed — while a tribe's data is read in again, Wild says so in plain words and how far it is.** The inbox row now reads "Wild is reading the data of Tribe … in again after the restart" and, once Wild reports it, "40 of 200 entries read in (20 %). About 2 min to go." Without a known total it says only that reading in has started.
  *Where:* the inbox row of a tribe being read in and the `wild up` wait line.
- **Fixed — a source you described as a text file read by columns also reads the same export saved as `.csv` or `.tsv`.** "Textdatei mit Strichpunkt" stored only `.txt`, so next month's bank export saved as `.csv` was skipped as filtered out. The source now stores every extension such a file arrives as, and its question card shows them all (TXT/CSV/TSV), so your yes covers what will be read. An extension you excluded stays excluded; a plain-text or document source is not widened.
  *Where:* the source question card in the inbox, and the intake run that reads the source's folder.

### Connectors, sources & documents

- **Fixed — A look at a folder you have not opened yet no longer loops.** When the assistant tried to read your own folder before you said yes to it, it was told how to name a folder for a new tribe even outside one, and kept declaring and looking again. It now asks for your yes on the folder's card instead.
  *Where:* `intake_file_sample` on a folder you have not said yes to.
- **Fixed — The liquidity and used-car example tribes read their CSV feeds again after install.** Since 0.5.0-rc.36, four feeds of the liquidity example (business partners, bank transactions, outbound and inbound invoices) and the used-car example's mobile.de inventory each held their process with "does not know which kind of file arrives", and nothing they received was read until you answered that card. The examples now say that these feeds receive CSV files.
  *Where:* a freshly installed liquidity or used-car example tribe. A tribe installed from an earlier example still shows the card: answer "CSV table" once per feed.
- **Fixed — Your own tribe keeps its keys status current.** The daily check of keys and sign-ins skipped the tribe every install starts with, so its keys status stayed as it was at start-up and a sign-in about to expire was never flagged; asking for that tribe's health answered "tribe not found". The daily check now covers it, and its health answer lists its readiness.
  *Where:* `system_vitals` for the `root` tribe; the vitals panel in the app.
- **Changed — A first read that the filter emptied names the file types.** When a source's first read took nothing in because its filter left every file out, the line now says which file types were left out, which types the source reads, and what to tell Wild so it reads them too.
  *Where:* the first-read line in the chat, after a source is connected.

### Desktop app

- **Fixed — A tribe opens without waiting for the assistant's search index.** After a change to a tribe's types, actions or triggers, opening it in the app could leave the window empty for 10 to 20 seconds while Wild refreshed the index the assistant searches for tools. Your data now loads straight away and the index refreshes in the background; only the tribe's list of tools still waits for it.
  *Where:* the Desktop app, opening a tribe.

### Install, start & upgrade

- **Changed — An older Wild that is still running next to the new one is stopped, and your inbox tells you.** When you start Wild after an update and an older Wild from the older Wild folder in your home is still running, Wild asks it to stop (it is never forced) and then stops its helper programs; helpers the older folder left running on their own are stopped before the start, so they no longer block it. Your data is not touched. The inbox shows a note saying how many programs were stopped, or, if the older Wild would not stop, what to do next. An older Wild started as a login service, or any older Wild on a Mac, used to lose its message broker while it kept running; it now keeps it. On a Mac, a profile whose name starts with another profile's name (`p` and `p-2`) is no longer mistaken for it.
  *Where:* the first start of Wild after an update; the inbox; `wild doctor` lists a helper the older folder left running.
- **Changed — When `wild up` gives up on a slow start, it tells you what to do next.** The message already named the step it was waiting on; it now adds one or two plain sentences for that step — for the profile backup, for example, that the backup is safe to repeat and `wild up` can simply be run again. If a start is still making progress after 30 minutes and you are at a terminal, Wild asks whether to keep waiting instead of giving up.
  *Where:* the message `wild up` prints when a start takes too long; available in English, German, Spanish and French.
- **Changed — A start that is applying updates shows how far it is.** While `wild up` waits on the profile update, the step now reads "… — 2 of 5" instead of one unchanging line.
  *Where:* the progress line `wild up` shows while a start is slow.
- **Fixed — A stop no longer fills the daemon log with one error per tool.** When the daemon shuts down while it is still registering what its tools can do, the log now carries one line saying how many could not be written, instead of one error for each.
  *Where:* the daemon log at `wild down`.
- **Fixed — A slow listener inside Wild can no longer hold gigabytes of messages.** Under a long run of writes into one tribe, a part of Wild that fell behind kept every message it had not read yet, so Wild's memory grew until the system stopped it, and its log filled with hundreds of thousands of identical warnings. Each such listener now keeps a small, fixed amount. What it has to skip is said once a minute in the log, naming what it listens to. The desktop app reloads what it shows, and a connected assistant gets a warning that notifications may be missing.
  *Where:* Wild's memory use under heavy writes; the daemon log (`connection.slow-consumer`).
- **Fixed — On a Mac, `wild down` no longer mistakes a closing portal for another program.** When the portal was already shutting down, `wild down` could warn that its process belonged to something else and forget about it — and a portal left running that way had no owner afterwards. A process that is shutting down is now recognised as Wild's own.
  *Where:* `wild down` on macOS; the warning "pid file names a process that is not this sidecar".
- **Fixed — File readers and connectors no longer go missing after a slow start.** When Wild took longer than about 30 seconds to start, some of its plugins — the readers for CSV, PDF or JSON files, connectors — came up without their tools, and the assistant could not use them until the next restart. They now come up with their tools however long the start takes. The daemon log now also names why a plugin's tools could not be loaded, not only that they could not.
  *Where:* every start of Wild, most often a restart on a busy machine.
- **Fixed — `wild down` no longer stops the helper programs twice.** It used to stop the local model servers and the message bus at the same moment Wild was stopping them itself, and on a Mac a model server stopped twice could crash on its way out. `wild down` now waits for Wild to finish, then stops only what is still left.
  *Where:* `wild down`
- **Fixed — starts after a restart are no longer slowed by old job history.** On a profile with a long history of finished jobs, a restart spent half a minute or more tidying that history before the tools came up. The tidy-up now runs in the background after the start, and it only opens the records that are old enough to go.
  *Where:* the time from a restart until the assistant's tools answer.

### Plugins & marketplace

- **Fixed — A plugin whose files are not the approved version is never run.** A plugin whose files had been swapped for another version was refused at start, but could still be run later when it was first used. It is now held back on every road, and the refusal says in plain words that its files are not the approved version.
  *Where:* any installed plugin; the daemon's start-up log.
- **Fixed — a plugin file that is not the approved one is replaced at the next start.** A file in the plugin cache whose bytes differ from what the install approved stayed for good; Wild now fetches the approved build again and says so once, e.g. "csv-parser was replaced with the approved version". A healthy start fetches nothing.
  *Where:* the plugins a profile started from a registry, at daemon start.
- **Fixed — `wild plugin sync` no longer stages a build for another Wild release.** Plugins built for a different release than this Wild used to be copied in under this Wild's file names. Sync now stops with a plain message, e.g. "the plugins in this folder are built for a newer Wild (0.4.7); this Wild expects 0.4.6 — update Wild or use matching sources", and writes nothing. The status line also says truthfully what became of your sidecar settings.
  *Where:* `wild plugin sync`.

### Command line

- **Fixed — `wild report` no longer shows a few tokens for a prompt of tens of thousands.** On the Claude CLI route nearly the whole prompt is read from or written to the cache, and the report counted only the uncached sliver. Its context-pressure section now counts cache reads and writes too and says so. With no chat in the last 7 days it says there were no turns instead of claiming the turns recorded nothing.
  *Where:* the "Context pressure" section of `wild report`.
- **New — See how much memory each tribe takes.** `wild tribe status --id <tribe>` now shows what the tribe's building blocks hold against their limit, whether its data is open and how much cache it may keep, and Wild's total memory. `wild debug vitals` ends with the same for every tribe, largest first. Both say plainly that the rest of Wild's memory is shared by all tribes and can't be split per tribe.
  *Where:* `wild tribe status --id <tribe>`, `wild debug vitals`.
- **Fixed — `wild metrics` shows the host's real memory.** It used to print 0 bytes for both total and free memory, which read as an empty machine. It now shows the host's RAM and what is free to use, and says "unknown" where the system can't tell.
  *Where:* `wild metrics`, `wild metrics --json`.

## 0.5.0-rc.36 — 2026-12-13

### Before you update

- **Changed — There is no daily cost limit until you set one.** A built-in limit of $10 a day used to stop some questions even when you had never set a limit. It is gone: with nothing set, the day runs uncapped. A limit you set yourself is kept, and it now stops every model call Wild makes for the chat, charged once.
  *Where:* `wild elder budget` (says "Limit: none set"), `wild elder budget --set 10`; in the app AI & Models → Daily limit; the tool `elder_ask` no longer has a limit of its own.
- **Changed — Wild needs about 2 GB of free disk room to start.** Every message stream now has a size limit, 2 GB in total, and Wild checks at each start that the disk holding your profile has room for them. What the message store already takes counts toward the 2 GB.
  *Where:* on a disk with less, Wild stops with "Wild can't start: …" and names how much is free. Free up space on that disk and start Wild again.

### Chat & assistant

- **Fixed — A long answer arrives whole.** A long answer could lose text for anyone reading more slowly than the model wrote, and in a terminal the end of a reply could go missing. Every reader now gets every part, in order, and each step of an answer starts on its own line.
  *Where:* the chat in the app, `wild chat`, `wild chat ask`.
- **Fixed — An answer that stops early says why.** When an answer ran into its step limit or the model failed, you could get an empty reply. You now get the reason, in your language, also when you asked from the command line or through a connected assistant.
  *Where:* the chat reply itself; `wild chat ask`; the tool `elder_converse`.
- **Fixed — A running answer survives closing the app.** If you quit or reloaded the app while the Elder was answering, the answer was gone from view. The app now finds the running answer again, and Stop works on it.
  *Where:* the chat in the app.
- **New — A pasted link gets an offer.** A web address pasted into the message box used to become a chip that was dropped when you sent the message. It now gets a tile that offers what to do with it, with further choices, such as putting it into a field, behind a "More" control.
  *Where:* the message box of the chat in the app.
- **Changed — An ask for a Tribe goes to that Tribe.** When you asked the main chat to do something in a Tribe ("create a task in …"), the Elder could wander through lists instead of handing the ask over, and the Tribe's own assistant could not run the Tribe's actions. The ask is now handed to the Tribe first, and what you type to a Tribe reaches an assistant that can run its actions.
  *Where:* the main chat and each Tribe's chat; the tool `tribe_converse` is now in an outside assistant's tool list from the start.
- **Fixed — Typing the answer works like pressing it.** Typing the label of an offered option (for example "Release") was read as a new question, so nothing was released. A typed label or number now answers the open offer. On the command line, offers are printed as numbered options.
  *Where:* the chat; `wild chat ask` (type the number).
- **Fixed — Wild speaks your language in more places.** Many cards, release summaries and refusals appeared in English, or in the language of whoever prepared them. They are now worded in the language of the person reading. A reply the model wrote in the wrong script is caught before you see it, and a Tribe modelled in a German session gets German field labels.
  *Where:* cards in the Inbox, the chat, release forms. For an assistant: in a non-English session, a new or changed field label, value word or type name must be given per language (the `{"de": …}` shape) or the `ddd_declare_…` tools refuse it; `atlas_describe` labels fields in the reader's word.
- **Changed — "New cards" counts from your last look.** The line that tells a connected assistant about new Inbox cards counted from the start of its session, so a second session repeated old news. It now counts from the last time you, as a person, looked.
  *Where:* the new-cards line at the end of tool answers.
- **Fixed — Steadier model connections.** A model reached through Claude Code was cut off as "silent" while one of its own tools ran for a long time. A self-run model behind a LiteLLM proxy reported no context size and had to be given one by hand. Both are fixed.
  *Where:* no setting; long tool runs no longer end the turn, and the context size is read from the proxy.

### Working through a connected assistant (MCP)

- **Fixed — Long answers reach an assistant whole.** Lists and descriptions longer than the size limit were cut in the middle, and some assistants then read nothing at all. Lists now come in pages of whole rows, and large descriptions come as an overview with named parts that can be read one by one.
  *Where:* paged with `limit` / `after`: `decision_inbox_list`, `decision_inbox`, `decision_history`, `intake_status`, `intake_held_rows`, `connector_status`, `flow_list`, `dashboard_widget_search`, `atlas_query` (op `pipelines`). Overview plus `section` / `part`: `ddd_read_model`, `atlas_describe`, `ddd_read_spec`, `tribe_readiness`.
- **Fixed — Tool search finds the tool, and says how to reach it.** Search results were too large for some assistants to read, good hits were pushed off the first page, and a found tool could fail with "no such tool". The first page now names every hit, later pages carry the details, and a hit says which tool family to open first.
  *Where:* `elder_tool_search` and `atlas_query` (op `tools`), later pages with `after`; the answer's `open_first` line names the step, `elder_family_open`.
- **Fixed — Tools stay available.** In a Tribe's view, the tools for starting the Tribe and answering a card were missing from the list; they are now always on it. An assistant that reconnected had lost the tool families it had opened. The family it opened last is now back on its list, and earlier ones as far as they fit.
  *Where:* `tribe_activate` and `decision_inbox_resolve` in a Tribe's view; the tool list of a new session on the same view.
- **Changed — A modelling call must say which Tribe it is for.** A modelling call that named no Tribe landed in the main Tribe's model unnoticed. Each such call now names an existing Tribe, or a Tribe that is still being founded, and is refused in plain words otherwise.
  *Where:* the `ddd_…` tools take `tribe`, or `founding: "<name>"` for a Tribe that `tribe_create` will create; `ddd_read_model`, `ddd_read_spec`, `ddd_declare_example` and `ddd_try_example` now require `tribe`.
- **Changed — Smaller changes to the modelling tools.** The allowed values of an action's input are now written as `enum_values`; the old `enum` is still read. A proposal's declarations accept the keys their own declare tools accept, and a declaration that names another Tribe is refused. A refused write rule on a key field now names a fix that works.
  *Where:* `ddd_declare_aggregate` and `ddd_declare_command` (`enum_values`); `ddd_declare_aggregate` also takes `link_said`; `ddd_remove_element` takes `said`; a value rename in `ddd_declare_migration` takes `label`; `ddd_propose` (`declarations`).
- **Changed — Entering keys is safer and more patient.** A key page could store a value under any name an assistant made up. It now takes only key names this installation knows. While you fill in the page, the waiting request is kept alive, and the "key is missing" sentence points an outside assistant to the key page instead of to Settings.
  *Where:* `connector_keys_enter`.
- **Changed — Plugin tools are checked and recorded.** With roles switched on, a person's role was not held against how risky a plugin's tool is. It is now, and the call is refused when the role does not reach. Every call of a plugin's tool leaves a record, and passwords and keys in its arguments are hidden, on the record and on the card that waits for your yes.
  *Where:* the decision trail and the Inbox card of a waiting call.
- **Changed — You see what you release.** The yes/no form an assistant shows before a gated action named only the action. It now also shows the card's own lines, for example the amount. A press by a named person is recorded as that person's. A tool call through `wild mcp` is refused when the person it acts for is no longer valid.
  *Where:* the release form in your assistant; `wild mcp`.

### Your data & models

- **New — One Tribe can use another Tribe's records.** A Tribe can lend a record type to another Tribe on the same installation, for reading. The borrower refers to those records with an ordinary relation instead of keeping its own copy (for example campaigns that point at the customer list of another Tribe). Reads go to the lender and show the records as they are now. A connected assistant's record answers carry the borrowed record's name when the lender's type has a title; the desktop app does not show that name yet. A type whose key is personal data is refused for lending, and the refusal says to give it a neutral key first. Views, rules and computed fields cannot filter, sort, group or sum by a borrowed reference; comparing it with a value works.
  *Where:* `lent_to` on `ddd_declare_aggregate` and `ddd_declare_projection`; a relation to a type another Tribe lends borrows it, through the tools and through `wild tribe apply`; `atlas_describe` shows `borrowed_from`.
- **Changed — Wild asks instead of guessing.** When the Elder had guessed what tells two records apart, or where the data comes from, the guess could land unasked. Such a guess is now put to you as a card, and a Tribe is founded or first started only after you have answered. A new field must say whether it is required, and changing a field's type or how strictly a link is enforced asks first.
  *Where:* cards in the Inbox and the chat; `ddd_declare_aggregate` and `ddd_declare_field` need `required` on a field they add.
- **Changed — Starting a Tribe is your decision.** The question that starts a Tribe is addressed to you and can no longer be answered by a model. A Tribe counts as ready when it has a success criterion or at least one declared expectation, and whichever change makes it ready raises the start question.
  *Where:* the start card in the Inbox; `tribe_activate` on a Tribe that is not ready answers `start_owed` with a sentence for you, and with the card (`card_id`) when one was filed.
- **New — A dead end becomes a choice.** When a source delivered records that are also entered by hand, or binding a source would leave a link to another record empty, the model got a refusal and the setup stalled. You are now asked which way to go, and only ways that will work are offered.
  *Where:* a card with the choices; for an assistant the `way_out` argument on `ddd_declare_source`, `ddd_declare_aggregate` and `ddd_declare_command`.
- **New — "Leave that out" is recorded as your decision.** When you tell the Elder to leave something out of a new Tribe, that is kept as a decline, and the founding overview and the release card say what will really be created and removed.
  *Where:* new tool `ddd_decline_element`; `tribe_founding_status`.
- **Fixed — A model change cannot quietly break or drop things.** A change that would break a flow card still waiting for your yes is refused. Declaring a type again no longer silently drops a relation or an action it had. An action removed from the model is retired after your yes instead of staying live.
  *Where:* `ddd_remove_element` (now also takes one action or one relation off a type); `wild tribe apply <path> --retire`; the card asking about each removed element.
- **Fixed — Records that name a missing record are kept.** A delivered record that pointed at a record not stored yet (a payment for a tenant Wild does not know yet) was refused. It is now stored and waits, and Wild says how many wait and for whom.
  *Where:* the intake reply and an Inbox note. The record list in the app does not show the waiting count yet.
- **Fixed — Records read better.** In the app, a record with an automatically generated key was titled by that long key; it is now titled by its title field. A connected assistant's record answers now also name a linked record when the link is stored under the relation's own name or points at a borrowed record, and say why when a link cannot be resolved. A Tribe's action accepts a plain number for a decimal amount. A view grouped by a link to another record works.
  *Where:* record pages in the app (title); the answers of `atlas_get_record`, `atlas_scan_records` and `atlas_find_records` (names under `labels`, problems under `unresolved`); a Tribe's own actions (decimal numbers); `ddd_declare_projection` (grouping by a link).
- **Fixed — Approvals of a Chief's changes.** A change a Chief wants to make to records now meets the same rule on every path, and your yes in the Inbox lands it. The yes applies only if the record has not changed since the Chief asked. A change that could never be allowed is refused at once instead of being put to you first. When you say no, the Chief is told. Two calls for two different records no longer collapse into one card.
  *Where:* the Inbox.
- **Fixed — Refusals say what went wrong.** Many refusals were a generic sentence, an engineer's text ("dispatch failed: …"), or raw English. A tool that stopped without an answer now says so in a plain sentence and tells you to try again. For a paused Tribe, Wild's chat answers "This tribe is closed.", and a connected assistant's data call is told that nothing was read and nothing was changed. Three model refusals now name the broken rule: a built-in function written without its parentheses, a required link over a text field, and grouping by a path.
  *Where:* the chat and tool answers.

### Connectors, sources & documents

- **New — Send a large file through an upload link.** A file could only reach Wild from an assistant inside a tool call, so its content went through the chat. A connected assistant can now ask for a one-time link and gets it with one `curl` line, which you run on the computer that has the file. The file lands in the source's folder without entering the chat and is read with the next sync. A link takes one file, is valid for ten minutes, and is made only over https or on the same computer; the default size limit is 32 MB. A link for a Tribe or source that does not exist, or for a source that reads a folder of your own, is refused before it is made.
  *Where:* new tool `intake_upload_link` (`tribe`, `source`, `file_name`); then `intake_sync`.
- **Changed — The kind of file is asked on its own card.** If you named a folder but not what kind of files it holds, you lost the folder answer and were asked again. The folder is now kept and the kind is asked separately. A table kind also asks for its columns when the folder holds no example file.
  *Where:* cards in the Inbox; `decision_inbox_resolve` takes a new `include_ext` when answering such a card; `ddd_declare_source`.
- **Fixed — A source that cannot be read is refused when you set it up.** A folder of documents with nothing installed to read it, or a source naming a reader that is not installed, was accepted and then never read a file, or was refused in engineer's words. It is now refused at once, in your language, naming the readers that are installed. A table file dropped where a document is expected is refused by name instead of being called empty.
  *Where:* the refusal in the chat and on `ddd_declare_source`.
- **Fixed — The first read waits for your yes.** The first read of a source said "taken in" before you had answered, and counted records the store had set aside as duplicates. It now waits for your answer, counts only what was stored, says what it holds back, and asks both questions when a key and another field are missing.
  *Where:* the first-read card and the intake reply.
- **Fixed — A document is not lost between reading and storing.** If the hand-over inside Wild failed at the wrong moment, a document was skipped and never read again. A document now counts as done only once it is stored or safely noted as still owed.
  *Where:* nothing to do; documents that were skipped before now arrive.
- **Changed — Documents fill more of the record.** A document source also fills the record types that point at its main record (for example the deadlines in a case file). A required file or arrival-date field is filled from the document itself instead of holding every record back, and a field can be filled from a column the source declares. The reader is told each field's label and which field is the record's name.
  *Where:* `ddd_declare_source` says "This source also reads from each file: …"; `filled_from` on a field of `ddd_declare_aggregate`.
- **Changed — Switching a connector on reads only what is tested.** Approving a connector now reads only the sources whose connection test is green; the others get their own way to a first read. A connector that was withdrawn is no longer named as installed.
  *Where:* the connector's switch-on card; `connector_status`.
- **New — A changed flow offers to run over what is already stored.** After you change a flow, the same yes offers to run it once over the stored records, or to run the delivered rows again.
  *Where:* the card after `flow_edit` or `ddd_propose`.

### Desktop app

- **New — "Keep Wild running" switch.** Making Wild start with your computer needed a command in a terminal. The app's settings now have a switch for it, behind your computer's own administrator prompt, and say in plain words what the current state is.
  *Where:* Settings → System & Wild → KEEP WILD RUNNING.
- **Fixed — The app says when Wild is stopped.** While Wild was not running, the app showed "could not be loaded" lines and cards that looked live. It now says once that Wild stopped, unexpectedly or not and since when, and the command line gives the same reason.
  *Where:* the overview ("Wild stopped unexpectedly — since …"), the Identity card ("Last known identity — Wild is not running, so this may be out of date."), `wild status`, `wild tribe status`.
- **New — See what takes how much space.** You can ask what uses the disk, for the whole profile and for each Tribe, and whether Wild cleans a store up by itself or it grows until you act. It only looks; nothing is deleted.
  *Where:* `wild gc status`; the Disk space card on the System page; ask the Elder (new tool `system_space`).
- **Fixed — The window always tells you something.** On a Mac whose display cannot draw the window (for example with no monitor attached), the app opened blank; it now shows an alert. On Linux, the app did not open when the tray-icon library was missing; it now opens without the tray icon.
  *Where:* the alert "Wild is running, but this window cannot show its content — …".
- **Fixed — Times and text read naturally.** Dates and times appeared in a technical form and in the wrong time zone, and change rows and Inbox questions showed formatting marks such as "##". Times are now shown on your clock in your format, those texts read plain, and a chart with several series gives each its own colour.
  *Where:* tables, record cards, charts, the list of changes and the Inbox in the app.

### Install, start & upgrade

- **Changed — Each Tribe has its own file space.** On macOS and Linux, each Tribe now gets an equal share of the disk for its files; Tribes you already have get theirs at the next start. When a Tribe's share is full, writing a file for that Tribe is refused with one plain sentence that says how much it holds, and messages and queued work keep running.
  *Where:* the refusal "This tribe's file space is full: …"; one note in the Inbox per Tribe.
- **Fixed — One Tribe cannot take the memory the others run on.** All Tribes drew on one pool of memory with no limit of their own. Each Tribe now has its own share; at the limit only that Tribe's work is turned away, with a plain sentence, and the other Tribes run.
  *Where:* the failing call says the Tribe is using all of the memory it is allowed; one note in the Inbox that closes by itself.
- **Fixed — Starting Wild twice is not an error.** A second start on a profile that is already running now says "Wild is already running on this profile" and ends without an error, so the keep-running service no longer trips over it. On Windows, the switch in the app sets the service up for the person who asked, not for the administrator who approved it; from an administrator's terminal you name that person and profile yourself.
  *Where:* the "Keep Wild running" switch; `wild service install`, on Windows with `--account` and `--profile`.
- **New — A stalled Wild leaves a trace.** When Wild stops making progress, it writes a record of the stall into its profile folder and logs once when it moves again. The log also says when lines were lost because the log writer was full. Run as a systemd service on Linux, Wild is restarted only when a part of it is past its hard deadline, and the log names that part.
  *Where:* the folder `system/stalls/` in the profile; the log lines marked `boot.runtime-stalled` and `daemon.log-lines-dropped`.

### Plugins & marketplace

- **Changed — The approval for a finished template build appears where you asked.** When a building block built from a marketplace template is finished, the question whether to approve it is now posed in Wild's chat, in the conversation that asked for it, with an approve button. Pressing it also settles the card in the Inbox.
  *Where:* the chat that asked for the build.

### Command line

- **New — `wild tribe archive`.** There was a command to bring an archived Tribe back, but none to archive one. The new command archives the Tribe, deletes nothing, and says how to bring it back. A Tribe you bring back is dormant until you start it.
  *Where:* `wild tribe archive <tribe>`; back with `wild tribe unarchive <tribe>`, then `wild tribe activate <tribe>`.
- **Changed — Commands say why Wild is not reachable.** Every command that finds Wild not running gives the reason, for example that it stopped unexpectedly. `wild service install` and `wild service remove` end with a distinct exit status and a last line that names the reason.
  *Where:* exit status 3, 4 or 5 with the line `wild-service-refusal: needs-privilege`, `no-mechanism` or `failed`.
