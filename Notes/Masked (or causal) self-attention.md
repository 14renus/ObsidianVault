Tabs: #transformers #intro 
transformer’s decoder uses a slightly more complex version of self-attention called masked, multi-headed self-attention

good explanation: https://cameronrwolfe.substack.com/p/decoder-only-transformers-the-workhorse

difference from bidirectional (vanilla) self-attention :
- mask future tokens from current query token

![[e57676b4-4a28-4627-96f0-bdb3928b7ccf_2360x622.webp]]