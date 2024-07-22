## Step 1 - Adding inputs to your flake.nix

```nix
{
  inputs = {

    spicetify-flake.url = github:yuu-fur/spicetify-flake;

    # Add any other inputs that you may need  
  };
}
```

## Step 2 - Adding `spicetify-flake` to the outputs

```nix
{
  inputs = {

    spicetify-flake.url = github:yuu-fur/spicetify-flake;

  };

  outputs = { ,spicetify-flake,...}:
  {
    # your configuration here
  }
}
```

## Step 3 - Setting up spicetify-flake configuration for home manager


```nix
{
  inputs = {
    nixpkgs.url = <your nixpkgs url>
    home-manager.url = <your home manager url>

    spicetify-flake.url = github:yuu-fur/spicetify-flake;

  };

  outputs = { nixpkgs,home-manager,spicetify-flake,...}:
  let
    system = "x86_64";
    pkgs = import nixpkgs {
      inherit system;
      config.allowUnfree = true;
    };
  in
  {
     homeConfigurations.<username> = home-manager.lib.homeManagerConfiguration {
        inherit pkgs;
        extraSpecialArgs = {inherit spicetify-flake;};
        modules = [
            ./home.nix
            ./spicetify.nix # the file where you will configure spicetify
        ];
      };
    }
}
```
