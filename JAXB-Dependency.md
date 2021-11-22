The **com.wizzer.mle.studio** Eclipse plugin has a dependency on **JAXB**. This dependency can be resolved by following the instructions below.

# Details

1. Go to _https://javaee.github.io/jaxb-v2/_ and download the standalone distribution (link at the very bottom of the page).
2. **jaxb-ri-2.3.1.zip** or whatever version is the latest shall be downloaded. Unzip it and copy the **jaxb-ri\mod\jaxb-api.jar** from the unzipped folder into the plugins folder of your Eclipse installation directory. You can place it in a **libs** folder of the plugin.
3. Go to Eclipse, open your project, right click the project name in **Projects** panel (left most) and choose "**Properties => Build Path**"
4. Under the **Libraries** tab, select **Classpath** and then click "**Add External JARs**" button. Browse and select the file you just copied to Eclipse's plugins folder.
5. Click "**Apply and Close**" 