# GLM_devcontainer

How to compile GLM:

1. git clone https://github.com/AquaticEcoDynamics/AED_Tools.git
2. cd AED_Tools
3. ./fetch_sources.sh glm
4. cd GLM
5. git fetch origin
6. git switch v4alpha
7. cd ..
8. ./clean.sh
9. ./build_glm.sh --no-gui
10. cd GLM
11. pwd

The GLM executable is at pwd/glm, where pwd is from step 11
