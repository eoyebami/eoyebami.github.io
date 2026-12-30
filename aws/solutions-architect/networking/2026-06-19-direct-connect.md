## Direct Connect
- [Overview](#overview)
- [Pricing](#pricing)

### Overview

* `Direct Connect` is literally what it means, it is a direct physical connection from your on premises to aws resources.
* There ae 3 components:
    - On premise network with firewall cgw
    - Direct Connect (DX) location
        * Not always owned by aws
        * A data center with aws routers that you can connect to
        * Your router will exist at this location
        * Your router will have a cross connection to the aws router which will send that traffic to aws services
    - AWS Cloud
        * Depending on whether or not your connection to private or public aws services, the aws router will have to go through a `vpn` gateway
* The whole idea of this is to bypass the internet entirely, and you'll be going through AWS backbone. For faster speeds and increased security

* NOTE: 
    - `DX` does not encrypt traffic by default
    - you'll need to set up a vpn tunnel using the `DX` as the transport path

![alt text](images/image-20.png)

### Pricing

* You'll be charged for port hours and outbound data transfers

### Private Virtual Interface

* allows you to reach resources inside your vpcs using private ip address
* you attach the `vif` to a `vpgw` which attaches to one `vpc` or to a `dxgw` which can be attached to `vpgw` on many vpcs in any region or account

* NOTE: cannot run a vpn through a `dx` because only the vpc's private ips are exposed to the `private vif` and the vpn endpoints exist outside of the vpc
    - the `vgw` does not have a cidr range for the vpn endpoint to live on, therefore you can't use a `private vif` to route vpn traffic through a `dx`

### Public Virtual Interface

* it allows you to reach aws public endpoints 
* `bgp` peering requires public ips and you advertise the public prefixes
    - allows you to resolve public aws endpoints but traffic still traverses the `DX` private pathway
* does not use a `dx gateway`

* NOTE: in order to run a tunnel through a `dx` it needs to be able to resolve the public ip of the vpn endpoint

### Transit Virutal interface

* it reaches aws transit gateways through a `dx` gateway
    - is similar to the `private vif` but allows you to direct traffic to multiple `vpcs` at scale

* NOTE: you can route a tunnel through a `dx` by using a transit vif to route through a `dx gateway` that advertises the route to the vpn endpoints that live on the `tgw` cidr
