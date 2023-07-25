# Distributing new versions of the modpack for players

**Note:** If you just want to use the modpack and play Cheesetown this guide is not for you :~)


This procedure needs to be completed when the server is being updated to a new version of Minecraft. Definitely for major versions, maybe for minor versions?


1. Create a new MultiMC instance inside MultiMC
2. Set the preferred version of Minecraft. It should be whatever you're upgrading the server to.
3. Change the instance name to `Cheesetown 2.0`
4. Set the instance icon to `cheesemany.png` (he hiding at da bottom of dis page)
5. Ensure the you select **Install Fabric** for the instance.
6. Under Servers, add an entry for Cheesetown so that new players can easily connect without needing to know the domain. It should be called `Cheesetown 2.0` with whatever applicable domain (currently `cheesetown.rocks`)
7. Using MultiMC, open the `.minecraft` folder of this instance.
8. Download the [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases) and drop it into the `.minecraft` folder.
9. In the instance window, navigate to `Settings` > `Custom Commands` (as per the [packwiz-installer docs](https://packwiz.infra.link/tutorials/installing/packwiz-installer/) 
10. Enable **Custom Commands**
11. In the **Pre-launch command** field, enter the following: `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/fogo-sh/cheesepack/main/pack.toml
`
12. Presumably, any changes that could be made to a MultiMC instance we would like to share with endusers can be done at this step.
13. Done! Now Export the instance by right-clicking it and selecting **Export Instance** > **MultiMC**


The resulting zipfile artifact can be hosted in this repo, and will allow endusers to quickly get up and running on Cheesetown.


![image](https://github.com/fogo-sh/cheesepack/assets/5544782/5ca6a3c2-499f-4b31-8383-8f0ef971924b)



![cheesemany](https://github.com/fogo-sh/cheesepack/assets/5544782/bc7ec1d5-0979-453f-9220-3cbcd60f5653)



