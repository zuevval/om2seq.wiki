# April
## Apr 20, 2024 (Sat)
- Watching [Глубокое погружение в Attention is all you need](https://www.youtube.com/watch?v=UNsp2bNB5VA) (watched till end 2 days ago)
- Reading
   - Charlie Lemann: [Visualizing Softmax](https://charlielehman.github.io/post/visualizing-tempscaling/)
   - Sebastian Raschka: [Understanding and coding the Self-attention mechanism of LLMs from scratch](https://sebastianraschka.com/blog/2023/self-attention-from-scratch.html)
- Coding
   - Installing NVIDIA toolkit: [how to find the nvidia cuda version](https://www.cyberciti.biz/faq/how-to-find-the-nvidia-cuda-version/)
     ```shell
     sudo apt install nvidia-cuda-toolkit
     nvcc --version
     ```
   - Installing PyTorch: [PyTorch / getting started](https://pytorch.org/get-started/locally), [Stack Overflow](https://stackoverflow.com/a/73555524) (3.34 GB)
     ```shell
     conda install pytorch torchvision torchaudio cudatoolkit -c pytorch -c nvidia -c conda-forge
     sudo apt install graphviz && pip install torchviz  # for visualizing; well, it broke typing-extensions (installed 4.11 instead of 4.5 required for pytorch)
     ```
- Extra
   - Intro to LLMs by Andrej Karpathy
       - 2 levels of fine-tuning: (a) q+a, (b) selecting the best model answer
       - model performance in next word guessing is well predictable based of N (number of parameters) and D (amount of documents seen during the training)
       - System 1 + System 2 thinking
## May
### May 01, 2024 (Wed)
- TeX
    - [Updating TexLive on Ubuntu (github.io)](https://puttym.github.io/update-texlive) - TBD return later when at home on WiFi
    - writing report
- Reading
    - [Analysis of Hi-C data for discovery of structural variations in cancer (Hi-C Breakfinder article, 2022)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9890901/)
    - [Hi-C as a tool for precise detection and characterisation of chromosomal rearrangements and copy number variation in human tumours (2017)](https://link.springer.com/article/10.1186/s13059-017-1253-8)

### May 05, 2024 (Sat)
- TeX
   - [TexStudio + TexLive + PATH - StackOverflow](https://stackoverflow.com/a/53014946)