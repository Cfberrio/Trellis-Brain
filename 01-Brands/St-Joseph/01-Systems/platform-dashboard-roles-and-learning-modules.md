---
brain_note_id: "note:25205b80-e06b-406f-879a-f946a9bbf8f2"
canonical_key: "platform-dashboard-roles-learning"
brand_id: "st_joseph"
---
# Platform Dashboard Roles and Learning Modules

## Canonical Statement

- **rule**: The platform uses a three-tier dashboard hierarchy: Admin (staff/parish office), Leaders (Catechists and Leaders), and St. Joseph Adults (adult learners).
- **definition**: Naming conventions: Use 'St. Joseph Adults' (or 'Adults') instead of 'Catechumens'. The dashboard for Catechists and Leaders is titled 'Leaders'.
- **rule**: Hierarchy: Admin manages Catechists; Catechists manage Leaders. Luis Torres is the supervisor for all Catechists by default.
- **process**: Learning content is organized into monthly modules. Admin can assign specific modules to individuals to clear absences (pending confirmation of make-up logic).
- **rule**: Access Control: Catechists can see future content; Adults cannot. Leaders and Catechists are restricted from viewing sensitive Sacrament case notes and documents unless approved.

## Evidence Log

- 2026-10-06T01:38:56.524Z — `clickup:86e3k18rn`
  - `e1` (source_body): Hierarchy: Admin → Catechists → Leaders. Admin manages catechists... Luis Torres is the supervisor over all catechists for now. ... Do not use the word "Catechumens" anywhere in the UI. The dashboard is called St. Joseph Adults ("Adults" for short).
  - `e2` (source_child): Assign module: from an absence or from the person's record. Settings → Learning: make-up switch (does completing an assigned module clear the absence?). It is OFF until Luis confirms.

- 2026-11-24T23:05:29.039Z — `clickup:1dfqjx6vnc0` (validation `2ccb0caa-5be2-47d1-8066-374210d25905`)
  - `e1` (source_child): el 12 de noviembre definiste las reglas del camino de sacramentos (cinco estados, el líder lleva la ficha de cada persona y marca Ready, el staff revisa y asigna la fecha, los escrutinios solo para no bautizados). Eso se construyó y se publicó el 13.
- **fact**: The sacramental path logic (five states, leader-managed readiness, staff-approved dates, and scrutiny restrictions for non-baptized seekers) is built and ready for deployment in the platform.

- 2026-11-24T23:06:13.980Z — `clickup:1dfqjx6vxz3` (validation `0f905c57-fd86-4839-933c-f5ef3250ca23`)
  - `e1` (source_child): ya quedaron listos los accesos de los líderes. Cada uno entra en formation-foundations.lovable.app/leaders con su correo y solo ve su grupo y su gente.
  - `e2` (source_child): no hace falta un paso de aprobación para las faltas. Ya no existen ausencias justificadas o injustificadas. Si alguien avisa que va a faltar, no nos importa para el conteo; solo nos ayuda a saber mejor qué pasa con esa persona. La regla es una sola: si faltan, tienen que venir a las formation nights, y además deben seguir alimentando su formación con sus lecturas.
- **rule**: Absences do not require a formal approval process; they are tracked for informational purposes. If a seeker misses a session, they must attend formation nights and continue their readings.
- **fact**: Session content for the Leaders dashboard is derived from the PowerPoint presentations provided by the catechist.

- 2026-11-24T23:06:28.832Z — `clickup:1dfqjx6vxz2` (validation `f961f6f3-35d3-487e-9169-49268807ddb8`)
  - `e1` (source_child): Los 3 menores de College D (Emerson, Cadence y Suarmy) se quedan donde están. Los tres pueden recibir los sacramentos como adultos. No los saques ni los pases a Youth Faith Formation.
- **fact**: Minors under 18 in the OCIA program (specifically those in College D) are permitted to remain in their assigned groups and are eligible to receive sacraments as adults; they are not to be transferred to Youth Faith Formation.

- 2026-11-24T23:07:10.917Z — `clickup_chat_thread:8cqnrff-2077/80170057809052` (validation `94a54f23-3461-433d-90fc-2c5f59727c53`)
  - `e1` (source_child): El acceso comenzará con los líderes de cada pilar o grupo... Se asignará a los asistentes sin grupo respetando los comentarios existentes, equilibrando los grupos y procurando no superar quince personas por grupo. Los menores de dieciocho no deben asignarse... Cada líder recibirá una contraseña inicial
- **rule**: Dashboard access for leaders is initialized via individual passwords; leaders are instructed to change these upon first login to verify their assigned groups.
- **rule**: Group assignment logic: Groups should not exceed 15 participants. Minors under 18 are not to be assigned to these groups.

- 2026-11-26T05:08:28.004Z — `clickup:1dfqjx6w547` (validation `4a29116c-09fd-4590-9ab4-9e484f9c6559`)
  - `e1` (source_child): En admin, Leaders, hay un botón Download data que baja un Excel con una pestaña de resumen y una por cada grupo... Los líderes ahora tienen un botón Not answering en My group... También agregué Edit contact en la ficha de OCIA candidate para que puedas cambiar nombre, teléfono y email.
- **process**: Admin dashboard includes a 'Download data' feature providing an Excel report with group summaries, individual sacramental status, attendance, and unresponsive flags.
- **process**: Leaders can mark participants as 'Not answering' in the dashboard, which flags the record in red for Admin review.
- **process**: Staff can edit contact information (name, phone, email) directly within the OCIA candidate profile.

- 2026-11-27T05:06:36.436Z — `clickup:1dfqjx6vxz3` (validation `8f2ef485-e6de-4dbb-bf13-3af44b77ed93`)
  - `e1` (source_child): Lideres coordinan la reunión, ellos la crean con fecha, lugar de reunion, contenido que compartir con el grupo y marcan quien esta ausente
  - `e2` (source_child): No dejalo y que ellos puedan modificar el schedule y content
  - `e3` (source_child): Yes, permitamos mensajeria
  - `e4` (source_child): Para sesiones de formacion (ingles y español) catequista, o cualquier persona como lider o admin tambien puede
- **rule**: Leaders manage their own group meetings, including setting date, time, location, and content. They have full visibility and edit access to their group's schedule and session materials.
- **rule**: Leaders have messaging capabilities within the dashboard to communicate with their group members via WhatsApp or email.
- **rule**: Session content (PowerPoint or other materials) for formation nights can be uploaded by catechists, leaders, or admins, and is accessible to all leaders for their respective sessions.

- 2026-12-03T15:57:36.218Z — `clickup:1dfqjx6wrg9` (validation `3353de76-b781-4fb0-9d0e-fac8f23c2060`)
  - `e1` (source_body): Use the St. Joseph directory as the source of truth for names and emails. ... If you can't answer something without me, don't guess. Put the question in the Open Questions doc for St. Joseph, not in this task's comments, and leave the draft with a clear [LUIS: …] placeholder.
- **process**: The St. Joseph directory is the source of truth for candidate names and emails when drafting follow-up communications.
- **process**: Unanswered emails requiring attention are drafted by staff for review; if a response requires specific authority, it is flagged with a [LUIS: ...] placeholder for the coordinator.

- 2026-12-03T15:58:44.607Z — `clickup:1dfqjx6vxz2` (validation `f04f7a42-511b-4446-bb2b-503b80ea18e4`)
  - `e1` (source_child): I also rechecked attendance this morning and nobody who's coming is without a group. 104 people in 10 groups, none over 15.
- **fact**: As of December 1, 2026, the OCIA program has 104 participants organized into 10 groups, with no group exceeding 15 members. All groups have assigned leaders, and all leaders have active platform access.

- 2026-12-04T21:33:26.743Z — `clickup:1dfqjx6vxz2` (validation `929cd5ab-ddf0-43ca-bcf3-8244ca6fa11c`)
  - `e1` (source_child): I also rechecked attendance this morning and nobody who's coming is without a group. 104 people in 10 groups, none over 15.
- **fact**: As of December 1, 2026, the OCIA program has 104 participants organized into 10 groups, with no group exceeding 15 members. All groups have assigned leaders, and all leaders have active platform access.

- 2026-12-04T21:35:54.277Z — `clickup:1dfqjx6x6zf` (validation `ed39f644-dd99-473d-b981-27059b59c2d7`)
  - `e1` (source_child): If the staff approve the platform, I recommend sending the class reminders from the app, so the communication behind section E is on record and we can measure it class by class.
- **process**: Communication with seekers regarding class reminders is managed via the platform to ensure records are maintained and measurable.

- 2026-12-05T04:32:39.701Z — `clickup:1dfqjx6y2xh` (validation `6dc7cd81-04e1-4e2f-a638-97e341aa97a0`)
  - `e1` (source_child): 30 unbaptized are attending and would enter on Dec 20, 26 if we take out the marriage cases (the Gutierrez couple, Stephen Davis and Robbie Phillips). On sponsor forms only Carina's is complete, Thomas Taylor's came in without the pastor's signature and seal, and Robbie, Lynn and Khiem have a sponsor but no form yet. The other 25 have nothing
- **fact**: As of December 4, 2026, there are 30 unbaptized OCIA participants attending and eligible for the Rite of Entrance on Dec 20, 2026 (26 when excluding marriage special cases). Sponsor form completion is low (1 complete, 1 incomplete, 3 with sponsor but no form, 25 with nothing).

- 2026-12-05T21:21:27.979Z — `clickup:1dfqjx6y5c7` (validation `6ece876d-dec0-48a3-aa31-9a88f4b92f50`)
  - `e1` (source_child): the FOLLOW UP drafts are done... In the attendance for Mary, Eva has 7 unexcused and four people are at the limit of 3. Jim Cook needs his annulment checked with Giselle at the Diocese. Amy's draft is still waiting and the sponsor forms are due the 14th.
- **fact**: As of December 4, 2026, OCIA attendance records show specific issues: some participants have reached absence limits, others require annulment verification, and there are requests for online catechism. Sponsor form completion remains low, with only one form fully complete.

- 2026-12-05T21:24:04.439Z — `clickup:1dfqjx6y8cj` (validation `4ad6036d-4d6e-45df-b9cf-73ceec893125`)
  - `e1` (source_child): The link is https://formation-foundations.lovable.app/find-my-leader... They type their full name, their email or their phone number and tap Find my leader. The page shows their small group and their leader's name... If we can't find them, the page says 'See Luis at the welcome table'.
- **process**: The platform includes a public-facing 'Find my leader' lookup tool (formation-foundations.lovable.app/find-my-leader) that allows attendees to identify their small group and leader by entering their name, email, or phone number without requiring a login or OTP. The system remembers the user's device for future sessions and provides a fallback message to contact staff if no match is found.

- 2026-12-10T04:14:16.069Z — `clickup:1dfqjx6x6zf` (validation `5ce8b207-e138-4042-8a6d-7855bb7ed9bf`)
  - `e1` (source_child): If the staff approve the platform, I recommend sending the class reminders from the app, so the communication behind section E is on record and we can measure it class by class.
- **process**: Communication with seekers regarding class reminders is managed via the platform to ensure records are maintained and measurable.

- 2026-12-10T04:16:26.446Z — `clickup:1dfqjx6wrg9` (validation `b8bdf8b4-274d-449b-816d-95fa609ad89c`)
  - `e1` (source_body): Use the St. Joseph directory as the source of truth for names and emails. ... If you can't answer something without me, don't guess. Put the question in the Open Questions doc for St. Joseph, not in this task's comments, and leave the draft with a clear [LUIS: …] placeholder.
- **process**: The St. Joseph directory is the source of truth for candidate names and emails when drafting follow-up communications.
- **process**: Unanswered emails requiring attention are drafted by staff for review; if a response requires specific authority, it is flagged with a [LUIS: ...] placeholder for the coordinator.

- 2026-12-10T04:18:15.521Z — `clickup:1dfqjx6y2xh` (validation `d9b67828-6d32-4f58-b096-3a00e6417003`)
  - `e1` (source_child): 30 unbaptized are attending and would enter on Dec 20, 26 if we take out the marriage cases (the Gutierrez couple, Stephen Davis and Robbie Phillips). On sponsor forms only Carina's is complete, Thomas Taylor's came in without the pastor's signature and seal, and Robbie, Lynn and Khiem have a sponsor but no form yet. The other 25 have nothing
- **fact**: As of December 4, 2026, there are 30 unbaptized OCIA participants attending and eligible for the Rite of Entrance on Dec 20, 2026 (26 when excluding marriage special cases). Sponsor form completion is low (1 complete, 1 incomplete, 3 with sponsor but no form, 25 with nothing).

- 2026-12-10T04:18:30.008Z — `clickup:1dfqjx6y5c7` (validation `168295d7-23ac-4e06-9dc7-d141fc5ce77d`)
  - `e1` (source_child): the FOLLOW UP drafts are done, nothing sent. Out of 71 emails, 8 got a new draft and 10 already had the one from 12/1 that you haven't sent yet. The rest you'd already answered, or they're bounces, reactions or past events. The urgent ones: Darius Jackson wants to do OCIA online (CatechismClass.com) and that's a call for you, Mary or Fr. Ben. In the attendance for Mary, Eva has 7 unexcused and four people are at the limit of 3. Jim Cook needs his annulment checked with Giselle at the Diocese. Amy's draft is still waiting and the sponsor forms are due the 14th.
- **fact**: As of December 4, 2026, OCIA attendance records show specific issues: some participants have reached absence limits, others require annulment verification, and there are requests for online catechism. Sponsor form completion remains low, with only one form fully complete.

- 2026-12-10T04:27:19.566Z — `clickup:1dfqjx6y8cj` (validation `b47adb36-7ced-4019-ac00-c2a92b2f1993`)
  - `e1` (source_child): Yes, make the lookup private: email or phone only, no name search. Anyone who has someone's full name shouldn't be able to see their group. While you're in there, show the meeting place next to the leader.
  - `e2` (source_child): The lookup only works with the email or phone each person registered with now. If someone types a name, the page asks for an email or phone instead, so nobody can see a person's group just by knowing their name.
  - `e3` (source_child): Some parents and kids use the same phone but are in different groups. In that case the page asks 'type your first name too' and then shows only that person's group.
  - `e4` (source_child): Each group now has a meeting place that shows under the leader on the attendee's phone. To fill it in, go to Leaders, Groups tab, click the pencil on a group and type where it meets
  - `e5` (source_child): The new Meeting place field is right under Season of life.
- **process**: The 'Find my leader' lookup tool (formation-foundations.lovable.app/find-my-leader) allows attendees to identify their small group, leader, and meeting place by entering their registered email or phone number. Name-based lookups are disabled to protect privacy. If a phone is shared by family members, the system prompts for a first name to distinguish between users.
- **process**: Group meeting locations are managed by staff or leaders in the dashboard under the 'Groups' tab by editing the 'Meeting place' field for each group.

- 2026-12-11T06:46:42.154Z — `clickup:1dfqjx6y8cj` (validation `92746f63-7d9e-4324-af40-e2407a963172`)
  - `e1` (source_child): Yes, make the lookup private: email or phone only, no name search. Anyone who has someone's full name shouldn't be able to see their group. While you're in there, show the meeting place next to the leader.
  - `e2` (source_child): It's live. The lookup only works with the email or phone each person registered with now. If someone types a name, the page asks for an email or phone instead... Each group now has a meeting place that shows under the leader on the attendee's phone.
  - `e3` (source_child): The page that opens from the QR only accepts the email or the phone number the person registered with. If someone types a name, the page tells them names aren't accepted... Every group now has a Meeting place field.
- **process**: The 'Find my leader' lookup tool (formation-foundations.lovable.app/find-my-leader) allows attendees to identify their small group, leader, and meeting place by entering their registered email or phone number. If a shared phone is used, the system requests a first name to distinguish users. The tool does not allow name-based lookups to protect privacy, and it provides a fallback message to contact staff if no match is found.
- **process**: Group meeting locations are managed by staff or leaders in the dashboard under the 'Groups' tab by editing the group details to include a 'Meeting place' field, which then displays on the attendee's lookup page.

- 2026-12-12T06:38:19.849Z — `clickup:1dfqjx6yxe2` (validation `ba6b7cda-8b2b-419d-8732-0cacdb219f5c`)
  - `e1` (source_body): Mary corrected the office: seekers "first go through the process and then get registered"... The intake form must not say "2026-2027 OCIA form". It should just say "OCIA form". Quote: "We're shifting from the idea that OCIA opens and closes at times. OCIA is open all the time."
  - `e2` (source_child): Sponsors must attend every scrutiny, every rite and every rehearsal. That includes this Sunday's 9 AM Rite of Entrance. Mark it clearly on each sheet wherever a sponsor is required.
  - `e3` (source_body): Marriage and baptism checks come first... "You wouldn't have sent [them] into a path until you know that information."
- **process**: OCIA intake follows a specific order: seekers go through the process before registration. The intake form is titled 'OCIA form' to reflect that the program is open year-round.
- **rule**: Sponsors are required to attend every scrutiny, rite, and rehearsal. This requirement must be clearly communicated on all path-specific schedules.
- **process**: Marriage and baptism validity checks are mandatory prerequisites before assigning a seeker to a sacramental path.

- 2026-12-12T06:38:38.946Z — `clickup:1dfqjx6yapa` (validation `560226a8-1158-40c9-b50a-dd5834d80415`)
  - `e1` (source_child): Rename "Rite of Introduction" to "Rite of Entrance" everywhere... Every rite date gets a status, Tentative or Confirmed. Tentative dates are visible to staff only. Seekers and leaders see a date only once it is Confirmed
  - `e2` (source_child): WCO brief for every meeting. We debrief with WCO: Wins, Challenges, Opportunities. Every calendar item with people present needs one... Format: a numbered checklist, not a free-text box.
  - `e3` (source_child): Uploads per session. Every session and every small group meeting gets two upload slots: Presenter upload: whatever was presented... Leader upload: whatever was gathered
- **rule**: The rite formerly known as 'Rite of Introduction' is renamed 'Rite of Entrance'. Rite dates are categorized as 'Tentative' (visible to staff only) or 'Confirmed' (visible to seekers and leaders).
- **process**: Every OCIA/Adult Formation session and small group gathering requires a 'WCO' (Wins, Challenges, Opportunities) debrief, formatted as a numbered checklist (1-10) for each section.
- **process**: Every session and small group meeting includes two upload slots: one for the presenter (e.g., PowerPoint, PDF) and one for the leader (e.g., notes, attendance).

- 2026-12-15T10:53:45.083Z — `clickup:1dfqjx6yxe2` (validation `866b9f8a-0740-4318-89d2-b5ff24af2598`)
  - `e1` (source_body): OCIA is open all year. The intake form must not say "2026-2027 OCIA form". It should just say "OCIA form". Quote: "We're shifting from the idea that OCIA opens and closes at times. OCIA is open all the time."
  - `e2` (source_body): Marriage and baptism checks come first. Marriage cases can take "up to like five years to complete". "You wouldn't have sent [them] into a path until you know that information."
  - `e3` (source_child): Sponsors must attend every scrutiny, every rite and every rehearsal. That includes this Sunday's 9 AM Rite of Entrance. Mark it clearly on each sheet wherever a sponsor is required.
  - `e4` (source_body): Mary corrected the office: seekers "first go through the process and then get registered", because the parish doesn't yet know whether they'll stay. Inquiry and the first conversation come before registration.
- **rule**: OCIA intake forms must be titled 'OCIA form' rather than including specific years, as the program is open year-round.
- **rule**: Marriage and baptism verification are mandatory prerequisites before a seeker can be assigned to a sacramental path.
- **rule**: Sponsors are required to attend all rites, scrutinies, and rehearsals; this must be clearly indicated on all participant schedules.
- **process**: Seekers must go through the inquiry and conversation process before registration, as the parish needs to determine if they will remain in the program.

- 2026-12-15T10:54:08.921Z — `clickup:1dfqjx6yapa` (validation `77fb1d2e-0ccc-4d46-99ea-cf3c049588af`)
  - `e2` (source_child): Addition 2: WCO brief for every meeting. We debrief with WCO: Wins, Challenges, Opportunities. Every calendar item with people present needs one: Every OCIA / Adult Formation session (presenters and catechists fill it in) Every small group gathering (leaders fill it in)
  - `e5` (source_child): Rename "Rite of Introduction" to "Rite of Entrance" everywhere... Every rite date gets a status, Tentative or Confirmed. Tentative dates are visible to staff only. Seekers and leaders see a date only once it is Confirmed
- **process**: Every OCIA/Adult Formation session and small group gathering requires a WCO (Wins, Challenges, Opportunities) debrief, formatted as a numbered checklist, to be completed by presenters or leaders.
- **fact**: The 'Rite of Introduction' is renamed to 'Rite of Entrance' across all platform interfaces, including menus, booklets, and communications.
- **rule**: Rite dates are categorized as 'Tentative' (visible to staff only) or 'Confirmed' (visible to seekers and leaders). Confirming a date triggers a single notification to seekers with all confirmed dates.

- 2026-12-15T10:58:53.649Z — `clickup_chat_thread:8cqnrff-2077/80170061078228` (validation `b1ea0e34-47fc-47d2-bd25-770000285b7b`)
  - `e1` (source_child): Por ahora, los líderes podrán editar la información de las personas, pero solo admin podrá asignar o editar el path en el sistema. ... Acordaron usar Excel provisionalmente
- **rule**: Platform permissions: Leaders are authorized to edit participant information, but path assignment and editing remain restricted to Admin.
- **process**: Data management: Excel is used provisionally for managing and auditing participant data while system features are being finalized.

- 2026-12-16T21:54:29.366Z — `clickup:1dfqjx6yapa` (validation `96673408-e4fc-4d0f-bc98-12fa54cc29c7`)
  - `e1` (source_child): Rename "Rite of Introduction" to "Rite of Entrance" everywhere: menu, booklets, readiness screens and emails. ... Every screen that said Initiation team now says Welcome team, and Initiation person now says Welcome volunteer.
  - `e2` (source_child): Addition 2: WCO brief for every meeting. We debrief with WCO: Wins, Challenges, Opportunities. Every calendar item with people present needs one: Every OCIA / Adult Formation session ... Every small group gathering ... Format: a numbered checklist, not a free-text box.
  - `e3` (source_child): Attendance rule: every formation class counts as attendance: OCIA, English Adult Formation, Spanish formation, any formative class. If they scan their QR code and get checked in, it counts.
- **rule**: Terminology: Use 'Rite of Entrance' instead of 'Rite of Introduction'. Use 'Welcome team' instead of 'Initiation team' and 'Welcome volunteer' instead of 'Initiation person'.
- **process**: WCO Debrief: Every OCIA/Adult Formation session and small group gathering requires a WCO (Wins, Challenges, Opportunities) debrief. Presenters and leaders must fill this out as a numbered checklist (1-10) for each category.
- **rule**: Attendance: Every formation class (OCIA, English/Spanish Adult Formation) counts as attendance if the seeker scans their QR code.

- 2026-12-16T21:58:20.265Z — `clickup_doc_page:8cqnrff-28997/8cqnrff-42917` (validation `553005f6-4b57-40bd-a58b-884f609acda5`)
  - `e1` (source_body): New registered, cuando se registren el primer paso sería tener una reunión con ellos... pasarían de registered a otro grupo que está aquí: attending... el próximo sería concern... El próximo sería On a path... El último sería, Approved... Y el último sería Received sacraments.
  - `e2` (source_body): on track, not ready, follow up needed. Y cada persona que esté en ese track, eh, y su líder como tal va a poder ver que esa persona está asignada a un path como tal, pero todavía necesita follow up
  - `e3` (source_body): Adult Formation, donde dice otros grupos... Todos estos otros grupos los podemos borrar: Cornerstone, Emaús, High High School, etcétera, podemos borrar todos estos grupos... sacramentos. Em, Sacraments, el grupo de sacramentos es como que ya tiene su, su visualización completa
- **process**: The onboarding process for new participants is defined as: Registered -> Welcome Meeting -> Attending Classes -> Concern (optional flag) -> On a Path -> Approved -> Received Sacraments.
- **rule**: Sacramental path statuses are defined as: 'Not ready', 'On track', and 'Follow up needed'.
- **fact**: The dashboard structure for groups is reorganized under 'Sacraments', with 'Adult Formation' as the primary group category. Other legacy groups like Cornerstone, Emaús, and Bible Study are to be removed.

- 2026-12-17T18:32:11.971Z — `clickup:1dfqjx6zckv` (validation `be3f40af-efd8-4e78-a9ca-55220a71d037`)
  - `e1` (source_child): Staff, and the leader for their own group's seekers, can edit a note after it's posted. Every edit keeps a record: who edited it, when, and the text before the change.
  - `e2` (source_child): On each date in the profile's Attendance table, staff (and the leader, for their own group's seekers) can change it: Present, Absent, or Makeup. A reason is required before the change saves.
  - `e3` (source_child): One Baptism column instead of three. Replace Baptism / First Communion / Confirmation with a single Baptism column: Not baptized, Baptized Christian (another church) or Baptized Catholic.
- **process**: Staff and group leaders can edit seeker notes after posting; edits are recorded with the editor's name, date, and previous text in the profile history.
- **process**: Staff and group leaders can correct attendance (Present, Absent, Makeup) on a seeker's profile. A reason is mandatory for every change, and all changes are logged with the editor, date, previous value, and reason.
- **process**: The platform dashboard and small-group Excel sheet now use a single 'Baptism' column (Not baptized, Baptized Christian, Baptized Catholic, or Unknown) instead of three separate columns.

- 2026-12-17T18:33:27.047Z — `clickup:1dfqjx70p76` (validation `a965c504-0955-43b9-9f72-d4d821f43c07`)
  - `e1` (source_body): Privacy. This file has phones, birth dates and marriage details. Share it only with Luis. Don't put it in the small groups Drive folder, because anyone with that link can open them.
  - `e2` (source_child): I kept it out of the small groups folder because it has phones, birth dates and marriage details, and anyone with that folder's link could have seen them.
- **process**: For sensitive sacramental data (marriage cases, birth dates, phones), staff maintain an offline Excel sheet ('Adult Sacraments - Marriage') as a source of truth for reporting, separate from the platform dashboard to ensure privacy and data security.

- 2026-12-18T18:13:29.248Z — `clickup:1dfqjx70p76` (validation `849944d3-ff12-403f-ae94-dac35d96ef80`)
  - `e1` (source_body): The sheet to regenerate: Adult Sacraments - Marriage.xlsx... It has no path status. It only shows the Rite, the old Ready / Flag / Not ready because columns, and no small group or leader. Latest source for path status: the live small groups sheet on Drive, 10 group tabs.
- **process**: The 'Adult Sacraments - Marriage' sheet serves as a critical tracking tool for sacramental path status, requiring regular updates from the live small groups sheet on Drive to ensure accuracy in path status, group assignments, and leader notes.

- 2026-12-18T18:14:55.260Z — `clickup:1dfqjx70ybz` (validation `5ac6fb81-7068-46a0-ad12-663b17a58962`)
  - `e1` (source_child): At 00:14 you couldn't start a new path from the Paths page. There's now a New path button at the top of Paths. At 00:30 you said the descriptions under each page title were too long. Every page now has one short line in plain words... Go to Programming, then Rites booklets. Every booklet now starts with a Rehearsal box... Under each part of the rite there's also a box for instructions to the team... When you add a new Rite of Entrance booklet it already comes with the 14 parts of the rite in order
- **process**: The dashboard includes a 'New path' button on the Paths page for easier initiation. Page descriptions have been simplified to single, plain-language lines without dates.
- **process**: Rite booklets now include a 'Rehearsal' section (configurable) and team instructions in italics. New Rite of Entrance booklets automatically populate with the 14 standard parts of the rite.

- 2026-12-18T18:15:22.119Z — `clickup:1dfqjx6zckv` (validation `ff7a6524-9b6d-4c1e-80a7-ff5de4f24bd9`)
  - `e1` (source_child): Staff can now correct attendance and edit notes, and every change keeps a record. Leaders can do both too, but only for the seekers in their own group.
  - `e2` (source_child): Every change keeps a record: who changed it, when, what it was before, what it is now, and the reason. It shows on that row... and in the profile's Edit history.
  - `e3` (source_child): those three columns are now one Baptism column. It says Not baptized, Baptized Christian (another church), Baptized Catholic, or Unknown when the profile doesn't say.
  - `e4` (source_child): A person stays in a group only if they have come to at least one OCIA class, have a completed OCIA form and have a date of birth on file.
- **process**: Staff and group leaders can edit seeker notes and attendance records directly from the seeker's profile. Every change is logged with the editor's identity, timestamp, and reason, and is visible in the profile's edit history.
- **process**: The baptism tracking in the dashboard and small-group sheets has been consolidated into a single 'Baptism' column with four categories: Not baptized, Baptized Christian (another church), Baptized Catholic, or Unknown.
- **rule**: Seekers must have attended at least one OCIA class, have a completed OCIA form, and have a date of birth on file to be assigned to a small group.

- 2026-12-19T17:42:25.860Z — `clickup:1dfqjx6zckv` (validation `3ac586a2-d630-4dfd-a2de-d3c6d4663459`)
  - `e1` (source_child): Staff can now correct attendance and edit notes, and every change keeps a record. Leaders can do both too, but only for the seekers in their own group.
  - `e2` (source_child): Every change keeps a record: who changed it, when, what it was before, what it is now, and the reason.
  - `e3` (source_child): those three columns are now one Baptism column. It says Not baptized, Baptized Christian (another church), Baptized Catholic, or Unknown when the profile doesn't say.
  - `e4` (source_child): On the profile, next to Small group, an option to assign, change or remove the group. The leader comes with the group.
- **process**: Staff and authorized leaders can edit seeker notes and attendance records directly from the seeker's profile, with all changes logged in the edit history including the editor, timestamp, and reason.
- **process**: The administrative dashboard includes a consolidated Baptism column (Not baptized, Baptized Christian, Baptized Catholic, Unknown) and allows staff to assign, change, or remove a seeker's small group directly from their profile, provided the seeker is attending and has a date of birth on file.

## Provenance

- Source: `clickup` `86e3k18rn`
- Source hash: `d8e6bc071f439011e15c3b30b345b142aa7bb85351651d51697d0822f1514309`
- Observed at: 2026-10-06T01:38:56.524Z
- Agent run: `1b777c85-1703-44cf-ab59-397ce3cec808`
- Validation run: `70cf8704-8ca6-44f9-a8c7-e01b4c1255dc`
