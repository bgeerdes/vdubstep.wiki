![](images/vdubstep_install.png)

1. Opening your app project file (no workspace file necessary), add the VDUBStep project as a subproject
2. In your target Build Phases, add *VDUBStep.framework* to your Link Binaries list
3. Add *VDUBStep.framework* to the Copy Files list, with a destination of Frameworks
4. `#import <VDUBStep/VDUBStep.h>` in files where appropriate