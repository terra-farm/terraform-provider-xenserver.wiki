Welcome to the terraform-provider-xenserver wiki!

# Usage

Build or download a binary for the Xenserver provider. In your home folder, create `~/.terraformrc`
with contents:

```hcl
providers {
  xenserver = "<full path here>/terraform-provider-xenserver"
}
```

You should now be able to use the provider in your Terraform code.