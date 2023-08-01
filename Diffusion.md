# Denosing Diffusion Probabilistic Models (DDPM)

1. text to image
2. variation of image
3. painting(remove)
4. text to animations

### Main-Idea<br>
: _"The essential idea is to systematically and slowly destroy struture in a data distribution through an iterative forward diffusion process. We then learn a reverse diffusion process that restores structure in data, yielding a highly flexible and tractable generative model of the data."_<br>
- diffused -> uniform -> original => following Gaussian-Distirubution
<p align="center">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/dc091e39-6442-4d34-8840-63c031659e02"><br>
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/906992ae-3153-4694-b4a7-3d8b58485f14"><br>

### Process&Mathematics
- β_t(normally 0~1), (σ_t)^2(normally β_t)
<p align="center">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/03c904c1-a61a-461a-bc74-92f8a6ac2d14">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/5eeeb6e7-ac56-483a-9df6-a99940b6a837">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/37235622-fef4-4efb-99ad-e018d65a190a">

<p align="center">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/dcb2935b-ab75-4b58-a245-9f34b7bcf6c7"><br>
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/40ae12f0-6548-4e32-9056-1fe3ad5b99a8">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/5dd22b30-dff4-41a1-b558-cc0d22c0180d">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/317ba3f5-0668-40a7-8c94-a297a9178e58">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/68724443-661a-4915-ac4c-b80d4584fae0">

- For training, Variational Upper Bound<br> -> xT(gaussian), t(timestep -> 얼만큼의 노이즈가 exists를 알려주는 요소)


<p align="center">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/e6b76dde-42cc-40d9-aae0-47c51d62599f"><br>
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d6dd1f0e-4b17-402a-bdd2-9d534317acc0"><br>

### Summary
1. Network architectures
2. Objective weighting(1 fixed)
3. Diffusion parameters(i.e., noise schedule =sequence of Betas)<br>
<p align="center">
<img width="800" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/24e9c9a1-fe8f-4f6a-9696-edaa0acccde2">






 


# Papers
- [Deep Unsupervised Learning using Nonequilibrium Thermodynamics](https://arxiv.org/pdf/1503.03585.pdf)<br>
- [Denoising Diffusion Probabilistic Models](https://arxiv.org/pdf/2006.11239.pdf)<br>
- [Improved Denoising Diffusion Probabilistic Models](https://arxiv.org/pdf/2102.09672.pdf)<br>
- [Diffusion Models Beat GANs on Image Synthesis](https://arxiv.org/pdf/2105.05233.pdf)<br>
- [Structured Denoising Diffusion Models in Discrete State-Spaces](https://arxiv.org/pdf/2107.03006.pdf)
➡️ [review](https://kimjy99.github.io/%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0/d3pm/)<br>
- [Diffusion Models in NLP: A Survey](https://arxiv.org/pdf/2303.07576.pdf)
- [Difformer: Empowering Diffusion Models on the Embedding Space for Text Generation](https://arxiv.org/pdf/2212.09412.pdf)<br>
- [SeqDiffuSeq: Text Diffusion with Encoder-Decoder Transformers](https://arxiv.org/pdf/2212.10325.pdf)
➡️ [review](https://kimjy99.github.io/%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0/seqdiffuseq/)

# Reference
* [Diffusion Summary](https://github.com/kwonminki/One-sentence_Diffusion_summary)
* [Diffusion Models | Paper Explanation | Math Explained](https://www.youtube.com/watch?v=HoKDTa5jHvg&list=PLZDvyveweUfpq52t1uv9B9TVNMshQh1EQ&index=5)
* [Diffusion Model 수학이 포함된 tutorial](https://www.youtube.com/watch?v=uFoGaIVHfoE&list=PLZDvyveweUfpq52t1uv9B9TVNMshQh1EQ&index=3)
* [Stable Diffusion 논문 리뷰](https://www.youtube.com/watch?v=7fBQDaJkcSU&list=PLZDvyveweUfpq52t1uv9B9TVNMshQh1EQ&index=4)
* [[Paper Review] Denoising Diffusion Probabilistic Models](https://www.youtube.com/watch?v=_JQSMhqXw-4)
* [Introduction to Diffusion Models](https://docs.google.com/presentation/d/1L6CmH_TrDz-ra5DsWKgo6w3ixP0G7kbO8FmsUBKbg-0/edit#slide=id.g1c18df24e83_0_27)