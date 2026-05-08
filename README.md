# GLM_devcontainer

git clone https://github.com/AquaticEcoDynamics/AED_Tools.git
./fetch_sources.sh glm
cd GLM
git fetch origin
git switch v4alpha
cd ..
./clean.sh
./build_glm.sh --no-gui
cd GLM
pwd