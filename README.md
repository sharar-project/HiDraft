# HiDraft

**Long Context Speculative Decoding with Hierarchical Drafter KV**

**Po-Shen Chen**<sup>*</sup>   **Brian J Chan**<sup>*</sup>   **Chi-Chih Chang**<sup>*</sup><br>
**Yahya Emara**   **Hen-Hsen Huang**   **Mohamed Abdelfattah**   **Kai-Chiang Wu**<br>
<sub>\* Equal contribution</sub>

National Yang Ming Chiao Tung University · Cornell University · Institute of Information Science, Academia Sinica

**[Paper (PDF)](paper/HiDraft.pdf)** · **[Blog post](https://sharar-project.github.io/blog/hidraft/)** · Code coming soon

HiDraft is a training-free, lossless method that gives a sliding-window speculative decoding drafter distant
context at the memory and drafting time of its window. In every verification pass, the target's attention selects
the pages of distant context the drafter reads next. The drafter's KV for unselected context is offloaded to host
DRAM, and the selected pages are fetched while verification is still running.

![Mean decode speedup over the target alone, comparing Default and Default + HiDraft. MTP head improves from 2.17× to 2.58×, DSpark from 2.35× to 3.26×, and DFlash2 from 2.82× to 4.04×.](paper/decode-speedup.png)

## Citation

```bibtex
@misc{chen2026hidraft,
  title  = {{HiDraft}: Long Context Speculative Decoding with Hierarchical Drafter {KV}},
  author = {Chen, Po-Shen and Chan, Brian J and Chang, Chi-Chih and Emara, Yahya and Huang, Hen-Hsen and Abdelfattah, Mohamed and Wu, Kai-Chiang},
  year   = {2026},
  month  = dec,
  note   = {Preprint}
}
```
