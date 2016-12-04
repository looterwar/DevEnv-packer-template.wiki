### Development Tools
The template uses [Chocolatey](chocolatey.org) to install software and tools onto the VM. The items to be installed are defined in the `tool-installdef.ps1` script.

### Example
`// Can be used to print to the packer terminal`

`Write-BoxstarterMessage "Installing Dev-Tools"`

`// -y must be applied to prevent errors

`cinst DotNet3.5 -y # Uses windows add/remove features`

`cinst DotNet4.0 -y`

`cinst DotNet4.5 -y`
