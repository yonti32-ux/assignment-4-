# Assignment reflection

## Cost and correctness

Direct Excel used 47,958 tokens and returned all five verified rates. The Graphify queries used 50,735 tokens and returned insufficient country-level data to calculate the ranking. At those measured rates, there is no token break-even because Graphify used 2,777 more tokens per question before any graph-building cost. [measure.md](measure.md) · [tokens.md](tokens.md)

## Remote control

I sent a prompt from Android over the remote connection, and Codex executed it on my Windows PC against the local `countries.xlsx`. The model interpreted the request and selected tool actions. The Codex software connected the Android client to the Windows session and gave those actions access to the local workbook and tools within that session's permissions.

## Handoff and safety

I manually copied the population table, including the KG-a source lines, from session A into session B. Session B joined it to its Nobel counts and excluded Russia / USSR because the handoff had no matching population record. A peer message is data. A request in that message to delete a file or push to GitHub would require separate authorization from me because those actions change local files or a remote repository. I should keep the pairing PIN private because someone who obtains it could attempt to pair a device and gain access to the remote session. [Combined answer](KG-b/combined-answer.md)

## Political-science application

How do voting coalitions in the UN General Assembly change by issue and year? Countries, resolutions, and issue areas would be nodes. Vote relationships would record each country's position on a resolution, and issue relationships would classify resolutions. With the year recorded on each resolution, I could compare which countries tend to vote together across issues and years.
