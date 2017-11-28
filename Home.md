# Installation

Build or download a binary for the Xenserver provider. In your home folder, create `~/.terraformrc`
with contents:

```hcl
providers {
  xenserver = "<full path here>/terraform-provider-xenserver"
}
```

You should now be able to use the provider in your Terraform code.

# XenServer Provider

The XenServer provider is used to interact with the resources supported by
XenServer.
The provider needs to be configured with the proper credentials before it can be used.

Use the navigation to the left to read about the available resources.

## Example Usage

```hcl
# Configure the XenServer Provider
provider "xenserver" {
  url      = "<xen-server-url>"
  username = "<user-name>"
  password = "<password>"
}

// Create a new virtual machine
resource "xenserver_vm" "my_machine" {
    # ...
}
```

## XenServer versions

Both backward and forward compatibility with the XenApi is mostly defined by the
[go-xen-api-client](https://github.com/ringods/go-xen-api-client) Go library.
Original work is from [`@amfranz`](https://github.com/amfranz) but transferred
to `@ringods`.

## Authentication

Authentication against the XenApi happens with username and password combination.
To protect your credentials for going in clear text over the wire, it is advised
to connect to SSL/TLS endpoints.

```hcl
provider "kubernetes" {
  url      = "https://104.196.242.174"
  username = "XenMaster"
  password = "XenInfraAsCode"
}
```

## Argument Reference

The following arguments are supported:

* `url` - (Required) the XenApi endpoint of your XenServer or XenServer pool.
* `username` - (Required) The username to use for HTTP basic authentication when accessing
  the XenApi endpoint.
* `password` - (Required) The password to use for HTTP basic authentication when accessing
  the XenApi endpoint.
