The GraphQL path works again. GitHub rejected the single-issue query for a
stray brace, and that query and the discover one for a `databaseId` field
that `EnterpriseUserAccount` does not have, so every check quietly fell back
to REST.
