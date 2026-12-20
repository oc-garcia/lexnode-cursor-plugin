# LexNode

Read Brazilian court records, movements, publications, case law and STJ qualified
precedents through your LexNode account, and follow the cases you choose. The
plugin connects Cursor to the LexNode MCP service and adds five workflows, written
in Portuguese for Brazilian legal practice:

- `consultar-processo`: read what the collection already holds for a case, request
  an updated consultation when asked, resume an earlier consultation by its
  identifier, or search the diary by case number, which has its own cost;
- `pesquisar-jurisprudencia`: search decisions and check STJ qualified precedents;
- `acompanhar-carteira`: create and manage monitors by case, OAB number, party
  name, term or CNPJ, only when you ask;
- `conferir-novidades`: read what the monitors delivered and open the available
  text of the findings you want to analyze;
- `consultar-calendario`: read the court calendar as a reference.

## Installing in Cursor

Open the plugin marketplace from Customize in the sidebar, find LexNode and select
Install, for the current project or for your user. The first time the agent calls
a LexNode tool, Cursor asks you to authorize the connection. The connection uses
OAuth: you sign in on the LexNode login page, never in the conversation, and the
consent screen shows the account you chose, the permissions and the daily credit
limit. Calls may consume credits from that account. Installing the plugin does not
start a search or create a monitor.

To try the plugin before installing it from the marketplace, copy this repository
into a folder named `lexnode` under the local plugins folder of Cursor,
`~/.cursor/plugins/local`, and reload the window. Removing the plugin and revoking
the connection in the LexNode portal are separate actions.

This repository distributes the plugin package. Its availability here does not
mean that it was reviewed or listed in the Cursor marketplace.

## Consultations and content

Give the case number and the court, or the identifier of an earlier consultation.
Reading the collection returns what is already available, with the date of each
record and without a new source query; an update is a separate consultation that
can continue in the background. Its attempt limit is not an expected delivery
time. Publications included with a case come from the available collection and do
not start a new diary search or ongoing monitoring; a diary search by case number
is a separate call. Follow the returned continuations to read the complete
content.

Monitors are created only when you ask, with the target confirmed, and use slots
of your plan. A case monitor also follows the publications for that case number
in the same slot, unless you ask to leave them out. Reading the updates without
filters marks the delivered events as read for that connection.

For legal research, state the question, the subject and any limits of court or
period. Read the decisions found and check the references in the official source.
The available register of qualified precedents is the STJ one; it does not
automatically include the themes of other courts.

Coverage and availability vary. A capture date describes the record received and
does not prove that no later act exists. Court calendars only support checking
potentially relevant dates and may be incomplete or outdated. They do not
calculate, validate or certify a procedural deadline, its start or due date. Any
simulation is an unvalidated estimate conditional on stated assumptions and
pending checks. A diary date alone does not establish publication, notice or the
start of a deadline. A qualified lawyer must verify official sources, applicable
rules and acts, and validate the final count.

## Connection and support

The only remote service declared is https://api.lexnode.com.br/mcp. The skills use
the tools of that connection, without running scripts, installing programs or
reading local files. Information sent in a tool call is processed by LexNode
according to its privacy policy, and the returned information is shared with the
assistant you chose. No skill creates a monitor without your request.

If the session expires, reconnect the account. If an operation is unavailable
because of permissions, balance or the account status, read the returned
information and contact whoever administers the account or support. Revoke the
connection in the portal when you want to end your access.

- [Connection guide](https://www.lexnode.com.br/docs/agentes)
- [Support](https://www.lexnode.com.br/contato)
- [Privacy](https://www.lexnode.com.br/legal/privacidade)
- [Terms](https://www.lexnode.com.br/legal/termos)

## License

The files in this package are distributed under the [MIT license](LICENSE). The
license covers the manifest, the instructions and the assets in this repository;
it does not license the LexNode engine, the remote service or third-party legal
content. Access to the service remains subject to the Terms and to the account
permissions.
