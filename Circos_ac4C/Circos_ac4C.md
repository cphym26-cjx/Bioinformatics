```javascript
# 在conda环境中直接安装
conda install circos -y

# 所有模块都ok，安装成功
circos -module
```

## <font style="color:rgb(34, 34, 34);">karyotype.txt (核型文件)</font>
```javascript
chr	-	chr1	chr1	0	2364278061	chr1
chr	-	chr2	chr2	0	2317450362	chr2
chr	-	chr3	chr3	0	2291775479	chr3
chr	-	chr4	chr4	0	2192534405	chr4
chr	-	chr5	chr5	0	2148190925	chr5
chr	-	chr6	chr6	0	2107674557	chr6
chr	-	chr7	chr7	0	2082167746	chr7
chr	-	chr8	chr8	0	2081484518	chr8
chr	-	chr9	chr9	0	2024734096	chr9
chr	-	chr10	chr10	0	1752849333	chr10
chr	-	chr11	chr11	0	1650012615	chr11
chr	-	chr12	chr12	0	1392452741	chr12
```

| **<font style="color:rgb(53, 53, 53);">列号</font>** | **<font style="color:rgb(53, 53, 53);">含义</font>** | **<font style="color:rgb(53, 53, 53);">示例值</font>** |
| :--- | :--- | :--- |
| <font style="color:rgb(53, 53, 53);">1</font> | <font style="color:rgb(53, 53, 53);">类型（通常是chr）</font> | <font style="color:rgb(53, 53, 53);">chr</font> |
| <font style="color:rgb(53, 53, 53);">2</font> | <font style="color:rgb(53, 53, 53);">是否显示（ - 表示显示）</font> | <font style="color:rgb(53, 53, 53);">-</font> |
| <font style="color:rgb(53, 53, 53);">3</font> | <font style="color:rgb(53, 53, 53);">元素 ID（内部使用）</font> | <font style="color:rgb(53, 53, 53);">hs1, chr1</font> |
| <font style="color:rgb(53, 53, 53);">4</font> | <font style="color:rgb(53, 53, 53);">标签（图中显示的名字）</font> | <font style="color:rgb(53, 53, 53);">1, chr1</font> |
| <font style="color:rgb(53, 53, 53);">5</font> | <font style="color:rgb(53, 53, 53);">起始位置（通常是 0）</font> | <font style="color:rgb(53, 53, 53);">0</font> |
| <font style="color:rgb(53, 53, 53);">6</font> | <font style="color:rgb(53, 53, 53);">终止位置（长度）</font> | <font style="color:rgb(53, 53, 53);">2148190925</font> |
| <font style="color:rgb(53, 53, 53);">7</font> | <font style="color:rgb(53, 53, 53);">颜色（可在配置中定义）</font> | <font style="color:rgb(53, 53, 53);">chr1</font> |


## <font style="color:rgb(34, 34, 34);">ticks.conf 染色体文件,设置颜色等</font>
```javascript
# 每 1u = 1 Mb
chromosomes_units = 15000000

show_ticks        = yes
show_tick_labels  = yes

<ticks>
    radius           = 1r
    color            = black
    thickness        = 2p

    # multiplier 决定标签数值：bp * 1e-6 = Mb
    multiplier       = 1e-6
    format           = %d MB
    skip_first_label = yes

    # 小刻度：每 50 Mb 一个刻度，不显示文字
    <tick>
        spacing        = 50u      # 50 Mb
        size           = 5p
    </tick>

    # 大刻度：每 100 Mb 一个刻度，显示标签：100 MB、200 MB...
    <tick>
        spacing        = 100u     # 100 Mb
        size           = 10p
        show_label     = yes
        label_size     = 18p
        label_offset   = 10p
        format         = %d MB
        label_parallel = yes
    </tick>
</ticks>
```

## <font style="color:rgb(34, 34, 34);">colors.ucsc.conf 染色体颜色配置文件</font>
```javascript
chr1  = 231,170,218
chr2  = 106,219,199
chr3  = 240,158,177
chr4  = 194,230,173
chr5  = 204,178,234
chr6  = 141,203,164
chr7  = 236,167,141
chr8  = 104,195,239
chr9  = 216,191,126
chr10 = 142,184,240
chr11 = 92,196,206
chr12 = 136,227,233
```

## ideogram.conf 根据colors文件给染色体上色
```javascript
<ideogram>

<spacing>
default = 0.005r
</spacing>

radius           = 0.9r
thickness        = 40p
fill             = yes
stroke_thickness = 1
stroke_color     = black

# 使用颜色文件（必须放在 ideogram 内或 circos.conf 顶部）
<<include colors.ucsc.conf>>

# 根据 chr 名称染色体上色
<rules>
    <rule>
        condition = true
        color = eval(var(chr))
    </rule>
</rules>

</ideogram>
```

## XM_FXM_MF数据
[FXM.txt](https://www.yuque.com/attachments/yuque/0/2025/txt/43008703/1765177723114-aaacf09f-6d1d-4b6b-a23b-769618b9171d.txt)[MF.txt](https://www.yuque.com/attachments/yuque/0/2025/txt/43008703/1765177723000-0ce8b68d-5a74-4fca-9c30-a0e108c88882.txt)[XM.txt](https://www.yuque.com/attachments/yuque/0/2025/txt/43008703/1765177723039-edab9c4d-143e-4850-bea5-2d1ac4bd676a.txt)

## **<font style="color:rgb(34, 34, 34);">circos.conf </font>**最终绘图配置文件
```javascript
# ------------------------- #
# 指定染色体结构定义文件
# ------------------------- #
karyotype = /home/wbh_0/ldx/Circos_ac4C_LncRNA/karyotype.txt

# ------------------------- #
# 设置 ideogram（圆圈）样式，包括位置、厚度、标签等
# ------------------------- #
<ideogram>
    <spacing>
        default = 0.003r  # 默认染色体间距
    </spacing>
    radius           = 0.85r  # 圆圈位置
    thickness        = 40p  # 圆圈厚度
    fill             = yes  # 是否填充
    stroke_color     = dgrey  # 边框颜色
    stroke_thickness = 0p  # 边框厚度
    show_label       = yes  # 是否显示标签
    label_font       = default  # 标签字体
    label_radius     = dims(ideogram,radius) + 0.05r  # 标签位置
    label_size       = 35  # 标签字体大小
    label_parallel   = no  # 标签是否平行显示
</ideogram>

# ------------------------- #
# 设置不同的图层（histogram）显示
# ------------------------- #
<plots>
    <plot>
        type        = histogram
        file        = XM.txt
        r0          = 0.85r
        r1          = 0.99r
        color       = blue
        fill_color  = blue
        extend_bin  = no 

        <axes>
            <axis>
                color        = vvlgrey  # 坐标轴颜色
                thickness    = 0.01p  # 坐标轴厚度
                spacing      = 1    # 坐标轴间隔
            </axis>
        </axes>

        <backgrounds>
            <background>
                color = rgb(253,251,250)  # 背景颜色
                y0    = 0
                y1    = 6  # 背景数值范围
            </background>
        </backgrounds>
    </plot>

    <plot>
        type        = histogram
        file        = FXM.txt
        r0          = 0.70r
        r1          = 0.84r
        color       = green
        fill_color  = green
        extend_bin  = no

        <axes>
            <axis>
                color        = vvlgrey
                thickness    = 0.01p
                spacing      = 1
            </axis>
        </axes>

        <backgrounds>
            <background>
                color = rgb(253,251,250)
                y0    = 0
                y1    = 6
            </background>
        </backgrounds>
    </plot>

    <plot>
        type        = histogram
        file        = MF.txt
        r0          = 0.55r
        r1          = 0.69r
        color       = orange
        fill_color  = orange
        extend_bin  = no

        <axes>
            <axis>
                color        = vvlgrey
                thickness    = 0.01p
                spacing      = 1
            </axis>
        </axes>

        <backgrounds>
            <background>
                color = rgb(253,251,250)
                y0    = 0
                y1    = 6
            </background>
        </backgrounds>
    </plot>
</plots>

# ------------------------- #
# 图像输出设置
# ------------------------- #
<image>
    dir   = .                # 输出目录
    file  = circos.png       # 输出文件名
    png   = yes              # 是否生成 PNG 图像
    svg   = yes              # 是否生成 SVG 图像
    radius = 1500p           # 图像半径大小
    angle_offset = -90       # 起始角度偏移
</image>

# ------------------------- #
# 引用外部配置文件
# ------------------------- #
<<include colors.ucsc.conf>>                  # UCSC 颜色定义
<<include ticks.conf>>                        # 刻度线设置
<<include /home/wbh_0/miniconda3/envs/circos/etc/colors_fonts_patterns.conf>>    # 字体、颜色、图案等通用设置
<<include /home/wbh_0/miniconda3/envs/circos/etc/housekeeping.conf>>             # Circos 内部默认设置
```

## 运行代码
```javascript
circos -conf circos.conf
```

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2025/png/43008703/1765197949319-ba493a5e-1a85-4a0c-a5dd-f80a26bc08dd.png)

