Updated RPCs
------------

- `listreceivedbyaddress` includes each transaction ID once per receiving
  address, including when several outputs pay that address. All matching
  outputs contribute to the reported amount.
