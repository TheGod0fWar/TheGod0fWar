<div align="center">

<a href="https://github.com/morothox/poker">
  <img src="./assets/hero.svg" width="100%" alt="morothox — data science · machine learning · game theory" />
</a>

<a href="https://github.com/morothox">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=38BDAE&center=true&vCenter=true&width=640&height=40&lines=argmax+E%5Bpayoff%5D;solving+games+one+regret+at+a+time;raw+data+%E2%86%92+features+%E2%86%92+models;Swim.+Bike.+Run.+Commit." alt="Typing animation" />
</a>

<br/>

<img src="https://img.shields.io/badge/Focus-Data%20%C2%B7%20ML%20%C2%B7%20Game%20Theory-38BDAE?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Solver-CFR-FF6B6B?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/OS-Arch%20Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Sport-Triathlon-c9d1d9?style=for-the-badge&labelColor=0d1117" />

</div>

<br/>

## `00` &nbsp;·&nbsp; whoami

```python
class Player:
    handle    = "morothox"
    role      = "student · data science"
    actions   = ["analyze", "model", "solve", "swim", "bike", "run"]
    languages = ["Python", "C", "C++", "Rust", "Bash"]
    exploring = ["counterfactual regret minimization", "game trees",
                 "binary exploitation", "low-level systems"]

    def utility(self, s):
        return insight(s) - regret(s)      # play the equilibrium, then exploit
```

<br/>

## `01` &nbsp;·&nbsp; strategy space

| Domain | Pure strategies | Payoff |
|:--|:--|:--|
| **Game theory** | CFR · Kuhn poker · no-limit hold'em game trees · hand evaluators | Strategies that can't be exploited |
| **Machine learning** | PyTorch · scikit-learn · CNNs · Q-learning · k-NN | Models that generalize, not memorize |
| **Data science** | Pandas · NumPy · Jupyter | Signal from noise — including my own training logs |
| **Systems & security** | C · C++ · Rust · Arch Linux · binary exploitation | Knowing what the machine actually does |

<br/>

## `02` &nbsp;·&nbsp; featured — poker solver

<a href="https://github.com/morothox/poker">
  <img src="./assets/kuhn.svg" width="100%" alt="Counterfactual Regret Minimization on Kuhn poker — equilibrium strategy and convergence" />
</a>

Each iteration, every information set updates its strategy by **regret matching**:

$$
\sigma^{t+1}(I, a) = \frac{R^{t,+}(I, a)}{\sum_{b \in A(I)} R^{t,+}(I, b)}
$$

and the *average* strategy $\bar{\sigma}^T$ converges to a Nash equilibrium as $T \to \infty$.

| Module | What it does |
|:--|:--|
| [`cfr_kuhn.py`](https://github.com/morothox/poker/blob/main/src/cfr_kuhn.py) | Vanilla CFR on 3-card Kuhn poker, 10⁷ iterations, reach-weighted average strategy |
| [`game_tree.py`](https://github.com/morothox/poker/blob/main/src/game_tree.py) | Betting tree for no-limit hold'em — fold / check / call / bet 33% / bet 50% … |
| [`cactus.py`](https://github.com/morothox/poker/blob/main/src/cactus.py) | Cactus Kev 5-card hand evaluator — prime-product hashing + precomputed lookup tables |
| `nlh_cfr.py` | *in progress* — scaling CFR from Kuhn to hold'em |

<br/>

## `03` &nbsp;·&nbsp; search, logic, probability, learning

<sub>From <a href="https://github.com/morothox/cs50ai">cs50ai</a> — one project per idea.</sub>

| Project | Idea | | Project | Idea |
|:--|:--|:-:|:--|:--|
| `tictactoe` | Minimax | | `heredity` | Bayesian network |
| `nim` | Q-learning | | `pagerank` | Markov chain · power iteration |
| `degrees` | Breadth-first search | | `shopping` | k-nearest neighbours |
| `knights` | Propositional logic | | `traffic` | Convolutional neural net |
| `minesweeper` | Knowledge-based inference | | `crossword` | Constraint satisfaction |
| `parser` | Context-free grammar | | | |

<br/>

## `04` &nbsp;·&nbsp; toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,c,rust,bash&theme=dark" alt="Languages" />
  &nbsp;&nbsp;
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn,arch,docker,git,vim&theme=dark" alt="Tools" />
</p>

| Area | Stack |
|------|-------|
| **Languages** | `Python` &nbsp; `C++` &nbsp; `C` &nbsp; `Rust` &nbsp; `Bash` |
| **Data / ML** | `PyTorch` &nbsp; `scikit-learn` &nbsp; `Pandas` &nbsp; `NumPy` |
| **Environment** | `Arch Linux` &nbsp; `Docker` &nbsp; `Git` &nbsp; `Jupyter` &nbsp; `Vim` |

<br/>

## `05` &nbsp;·&nbsp; telemetry

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=morothox&show_icons=true&hide_border=true&bg_color=0d1117&title_color=38BDAE&icon_color=38BDAE&text_color=c9d1d9" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=morothox&layout=compact&hide_border=true&bg_color=0d1117&title_color=38BDAE&text_color=c9d1d9" alt="Top languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=morothox&hide_border=true&background=0d1117&ring=38BDAE&fire=FF6B6B&currStreakLabel=38BDAE&sideNums=c9d1d9&sideLabels=c9d1d9&dates=8b949e&currStreakNum=c9d1d9" alt="Streak" />

</div>

<br/>

## `06` &nbsp;·&nbsp; regret log

```diff
+ scaling CFR from Kuhn poker to a no-limit hold'em game tree
+ building ML projects end to end — raw data → clean features → trained, evaluated model
+ analyzing my own swim / bike / run training data
+ reading more theory than tutorials, on purpose
- tutorial hell
```

<br/>

<div align="center">

<img src="./assets/footer.svg" width="100%" alt="" />

<a href="https://github.com/morothox"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=white" /></a>
<!-- TODO: replace with your real LinkedIn URL -->
<a href="https://linkedin.com/in/your-profile"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<!-- TODO: replace with your real email -->
<a href="mailto:your.email@example.com"><img src="https://img.shields.io/badge/Email-38BDAE?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<br/><br/>

<sub><i>Swim. Bike. Run. Commit.</i></sub>

</div>
