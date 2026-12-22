# MCP Server for the Jina.ai Reader API

Full Walkthrough here:

https://dev.to/asragab/building-a-model-context-protocol-server-using-jinaai-and-fastmcp-in-python-1od8

## Whiteboard integration test

The standalone Amp plugin upload test uses a documentation-only pull request
and a short synthetic transcript. It does not change server behavior or include
private conversation history.

A second documentation-only pull request tests the automatic upload from an Amp
orb. It attaches a redacted transcript of the Amp turn that made the commit.
