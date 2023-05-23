# WZG contribution from Jiwoong
## Anomalous Quartic Gauge Coupling

### 1.Generator

### 2.Analysis

2.1 Ntuplizer : SMP 와 같은 코드를 이용하면됩니다.  

2.2 Plotter

SMP analysis 코드와 달라진 점 위주로 설명.  
Reweight와 m(lllA) 를 사용한다는점이 가장 큰 차이점.  

- Working Directory: GSDC server /cms/ldap_home/jwkim2/New_ccp/plot/년도/aQGC_dim8  
- AddHist_help_aQGC.py
  - Cut을 주는 Major source code. M(lllA)를 on-the-fly로 정의해서 branch를 달아준다.
  - M(lllA) 외의 branch는 무시한다 (코드 진행시간 단축).
  - 같은 working directory에 있어야함. aQGC 외에는 한 단계 상위 디렉토리에 있는데, aQGC용과 달라서 디렉토리 구분이 필요. (이름은 다르지만 혹시나 겹칠 경우 생기는것 방지).

- N01_Prepare_hist.py
  - Reweight 들을 고려하여 branch 이름을 만든다: rewieght 1 reweight 2.... 
  - I/O만 하고, 여기서 실제로 돌리는 코드는 AddHist_help_aQGC.py
  - 지금 여기서 bottle-neck 이 발생하는데, 이유 알아보기

- N02 N02_Plot.py
  - Reweight 몇개를 넣어서 M(lllA) distribution에 함께 보여준다.


## FakePhoton Analysis

### 1. FakeFraction 을 측정하기 위한 3개의 template 을 만들 수 있는 MR(measurement region) Ntuple 을 생성한다.
   - (최근 photon pT < 20 -> 15 로 변동 주의)

   - 1.1 Ntuple 을 condorJob 으로 생성하는 코드:  https://github.com/JW-corp/WZG/blob/main/NanoAOD/local_condor_run/run_condor_FakePho.py
   - 1.2 Ntuple 생성을 위해 post process 하는 코드: https://github.com/JW-corp/WZG/blob/main/NanoAOD/local_condor_run/FakePhoton/CR_full_Template_postproc.py

      - 주의: Module 코드를 같은 디렉토리에서 불러서 쓴다: https://github.com/JW-corp/WZG/blob/main/NanoAOD/local_condor_run/FakePhoton/CR_full_Template_postproc.py#L12
   - 1.3 Ntuple cut이 들어가는 module 코드: https://github.com/JW-corp/WZG/blob/main/NanoAOD/local_condor_run/FakePhoton/CR_full_Template_Module.py