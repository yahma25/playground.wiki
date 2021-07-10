# curl

## 설치

### Mac, Linux

* 내장되어 있음

### Windows

[Chocolatey Install](https://chocolatey.org/install)

1. PowerShell 실행 (관리자 권한으로 실행 - 권한이 필요한 명령이 있음)
2. Get-ExecutionPolicy
  * `Restricted`가 출력되면, `Set-ExecutionPolicy AllSigned` or `Set-ExecutionPolicy Bypass -Scope Process` 실행
  * 권한 오류가 발생하면, 관리자로 PowerShell 실행
3. 다음 명령어 실행 `Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`
4. 설치된 경로(`C:\ProgramData\chocolatey`) 확인
5. 이제 `choco xxx` 와 같은 명령어 실행 가능
6. `choco install curl` 실행
7. 스크립트 실행 여부를 묻는다면 `Y or A`
8. `Get-Alias` 명령어를 실행해보면, 리스트 - CommandType 중 `curl -> Invoke-WebRequest`로 설정된 것을 확인할 수 있음.
  * PowerShell 3.0부터 `Invoke-WebRequest`라는 cmdlet이 도입되었으며, http/https 요청을 실행할 수 있음.
  * curl 자체를 이용할 것이므로 `Remove-Item alias:curl` 실행
