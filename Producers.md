# Producers

Producers are services which create Events based on external information sources. Producers should do their best to specify a unique `User-Agent` header for identification by consumers.

An example producer is a service which integrates with the Slack Events API and sends new messages posted in Slack as an Event to Dr.Gero.