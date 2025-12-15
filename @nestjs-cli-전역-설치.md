✅ 1️⃣ brew install nvm
이미 설치돼 있으면 “already installed” 뜸 → 무시

✅ 2️⃣ nvm 디렉토리 생성
mkdir -p ~/.nvm

✅ 3️⃣ ~/.zshrc 에 nvm 로드 설정 추가
nano ~/.zshrc

맨 아래에 그대로 복붙 👇
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"

저장: Ctrl + O Enter Ctrl + X

✅ 4️⃣ 설정 다시 로드
source ~/.zshrc

또는 터미널 완전히 껐다 켜도 됨

nvm --version
# 0.40.3

nvm install 20
nvm use 20

node -v
# v20.x.x

✅ 5️⃣ 마지막으로 Nest CLI 전역 설치
npm install -g @nestjs/cli

nest --version
#11.0.14