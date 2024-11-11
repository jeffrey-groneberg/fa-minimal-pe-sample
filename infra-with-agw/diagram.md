```mermaid
graph TD
    subgraph vnet_fa["Virtual Network - Function App (vnet-fa)"]
        subnet_pe["Subnet - Private Endpoints (subnet-pe)"]
        subnet_fa["Subnet - Function App (subnet-fa)"]
    end

    subgraph vnet_agw["Virtual Network - Application Gateway (vnet-agw)"]
        subnet_gw["Subnet - Application Gateway (subnet-gw)"]
        subnet_pe_gw["Subnet - Private Endpoints AGW (subnet-pe-gw)"]
    end

    pe_blob["Private Endpoint - Blob"]
    pe_file["Private Endpoint - File"]
    pe_queue["Private Endpoint - Queue"]
    pe_function["Private Endpoint - Function App"]

    dns_zone_blob["Private DNS Zone\nprivatelink.blob.core.windows.net"]
    dns_zone_file["Private DNS Zone\nprivatelink.file.core.windows.net"]
    dns_zone_queue["Private DNS Zone\nprivatelink.queue.core.windows.net"]
    dns_zone_function["Private DNS Zone\nprivatelink.azurewebsites.net"]

    dns_link_blob["DNS Zone Link - Blob"]
    dns_link_file["DNS Zone Link - File"]
    dns_link_queue["DNS Zone Link - Queue"]
    dns_link_function["DNS Zone Link - Function"]

    agw["Application Gateway"]

    %% Connections within vnet_fa
    vnet_fa --> subnet_pe
    vnet_fa --> subnet_fa

    %% Connections within vnet_agw
    vnet_agw --> subnet_gw
    vnet_agw --> subnet_pe_gw

    %% Peering between VNets
    vnet_fa <-->|"VNet Peering"| vnet_agw

    %% Private Endpoints in subnet_pe
    subnet_pe --> pe_blob
    subnet_pe --> pe_file
    subnet_pe --> pe_queue

    %% Private Endpoint in subnet_pe_gw
    subnet_pe_gw --> pe_function

    %% Private Endpoints linked to DNS Zones
    pe_blob --> dns_zone_blob
    pe_file --> dns_zone_file
    pe_queue --> dns_zone_queue
    pe_function --> dns_zone_function

    %% DNS Zones linked to DNS Zone Links
    dns_zone_blob --> dns_link_blob
    dns_zone_file --> dns_link_file
    dns_zone_queue --> dns_link_queue
    dns_zone_function --> dns_link_function

    %% DNS Zone Links linked to VNets
    dns_link_blob --> vnet_fa
    dns_link_file --> vnet_fa
    dns_link_queue --> vnet_fa
    dns_link_function --> vnet_agw

    %% Application Gateway in subnet_gw
    subnet_gw --> agw

    %% Application Gateway accessing Function App via Private Endpoint
    agw --> pe_function