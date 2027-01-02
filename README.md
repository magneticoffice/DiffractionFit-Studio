# DiffractionFit Studio

**DiffractionFit Studio v4.3.0** · Rietveld refinement of X-ray and neutron powder diffraction, nuclear and magnetic.

**Updated 2027-01-02:** new window interface (LabWeb beta 2.7) with corrections to file import and export, autosave, and the Stop button. Work autosaved by the former interface is not shown in the new one, but project files saved with "Export project" can be imported. The manuals still show the former interface. The former version remains in the commit history.

## Quick start

1. Choose [DiffractionFit_Studio_En.html](DiffractionFit_Studio_En.html) for English or [DiffractionFit_Studio_Zh.html](DiffractionFit_Studio_Zh.html) for Traditional Chinese. On GitHub, select **Download raw file**. You can also use **Code → Download ZIP** and extract the archive.
2. Open the downloaded HTML file in Chrome or Edge on a desktop computer. The program runs locally without installation.
3. Open powder data and a CIF, or load an example.
4. Check the wavelength, zero, profile and background.
5. Refine scale and background first, then the cell and widths, and finally positions and displacement parameters.
6. Run sequential refinements for a series, then save or export.

Both files contain the same application with different default languages. The PCSMO example contains measured 120 K − 190 K difference data; the other examples are simulated. Only constant-wavelength data are supported. Check results with GSAS-II or FullProf before publication.

**Fixed in 4.0.5:** the built-in X-ray scattering factors of V, V¹⁺ and V⁴⁺ were zero in 4.0.3 and 4.0.4. Repeat X-ray refinements that contain these species; neutron results are not affected.

User manual: [PDF](DiffractionFit_User_Manual_EN.pdf) · [Word](DiffractionFit_User_Manual_EN.docx)

## 繁體中文

**2027-01-02 更新**：改為新的視窗介面（LabWeb beta 2.7），並修正檔案匯入與匯出、自動存檔及停止按鈕的問題。舊介面自動存檔的內容不會出現在新介面；用「匯出專案」存下的專案檔可以匯入。使用手冊仍是舊介面的畫面。舊版保留在版本紀錄（commit history）中。

X 光與中子粉末繞射 Rietveld 精修：核結構與磁結構、定量相分析、晶粒尺寸與應變、傳播向量搜尋、Fourier 圖、鍵價和，以及隨溫度、磁場或壓力的序列精修。

下載 [DiffractionFit_Studio_Zh.html](DiffractionFit_Studio_Zh.html) 後，以桌面版 Chrome 或 Edge 直接開啟即可使用，不需安裝。也可以選擇 **Code → Download ZIP**，解壓縮後開啟 HTML。PCSMO 範例含有實測的 120 K − 190 K 差值數據，其他範例為模擬數據。僅支援固定波長數據。發表前請以 GSAS-II 或 FullProf 核對結果。

**4.0.5 版修正：** 4.0.3 與 4.0.4 版內建的 V、V¹⁺、V⁴⁺ X 光散射因子為零。含這些物種的 X 光精修須重新執行；中子結果不受影響。

使用手冊：[PDF](DiffractionFit_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.pdf) · [Word](DiffractionFit_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.docx)

## Authors

Chun-Yi Cheng（程浚邑） and Chun-Chuen Yang（楊仲準）  
Magnetic and Energy Materials Laboratory, Department of Physics, National Central University, Taiwan  
國立中央大學物理學系 磁性與能源材料實驗室

[線上版 Online version](https://sites.google.com/view/magneticenergylab/%E5%85%AC%E7%94%A8%E7%A8%8B%E5%BC%8F/%E7%B5%90%E6%A7%8B%E7%B2%BE%E7%AE%97%E7%A8%8B%E5%BC%8F) · [實驗室網站 Laboratory website](https://sites.google.com/view/magneticenergylab/)
