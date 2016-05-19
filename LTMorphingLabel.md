Welcome to the LTMorphingLabel wiki!

ZL
2015年12月16日


LTMorphingLabel解读

	在GitHub搜索swift，在靠前的两页中你会看到LTMorphingLabel这个项目。运行这个库，我相信你会被震撼到。我Google了所有网站，顶多就是介绍怎么使用这个库，都比较粗显。说实话，如果是在职状态我应该不会下这个恒心去解剖这个库的。在看这个库的过程，比较难的。但是每每想到放弃，就会因为其美好的架构精致的特效而打消这个念头。跟平时看的代码不太一样，像文言文般组织考究内容精炼，同时阅读理解起来会相对辛苦些。
	我只是阅读者，同时也想把自己解读的知识理解的想法传递给更多的人。我说说这篇文章的组织结构：一、学习字符是怎么运动的；二、整体框架；三、scale特效。代码：https://github.com/zl00/LTMorphingLabel.git
















	第一章 NSString+LTMorphingLabel实现
	强烈建议真爱粉从这个章节去理解MorphingLabel。原著中有些逻辑我觉得没有必要，做了些修改：https://github.com/zl00/LTMorphingLabel.git 如果想通过此文学习该库的话，还是看这个代码比较好。
	好了，进入到正题。MorphingLabel的主要逻辑：“充分利用前一句话（previousText）存在的字符”。举个栗子：前一句话（previousText）是“AB”，后一句话（text）是“BAB”，那么在现实后一话（text）时就充分利用previousText的A字符和B字符，也就是在呈现text时会看到：
	1.previousText的A字符移到第二个位置；
	2.previousText的B字符移到第一个位置；
	3.但是text还缺少一个字符B，再生成一个B字符。［TODO：见慢动作］

	上面的实例，我们可以抽象成下面两个问题：
	1.previous position:这个位置原来字符需要怎么运动：移动，丢弃；
public enum LTOriginPositionActionType: Int {
	case Reuse(Int)
	case Discard = 1
}



	2.current position:这个位置现在字符需要怎么产生：新产生，其他位置移动过来，不存在字符。
public enum LTCurrentPositionActionType: Int {
	case None
	case Old
	case New
}

	上面的2个enum是和原著不同的地方，我个人比较欣赏自己的设计，我将原著里的绞着的概念查分成最小的单元。好处就是，你在理解的时候会简单很多。
	首先，默认所有的位置上：原字符是.Discard，新字符是.New。但是，如果新字符没有原字符那么长，那超出部分的位置应该修正为：新字符是.None。
    	var diffResults = Array(count: max(lhsLength, rhsLength), repeatedValue: LTCharacterDiffResult())
    	if rhsLength < lhsLength { for index in rhsLength..<lhsLength { diffResults[index].currentPositionAct = .None }}

	其次，你要以previousText作为参照，拎出其每个字符，查看字符可以安置在text的哪个位置。相应被安插的位置，则currentPositionAct = .Old.
	diffResults[leftIndex].originPositionAct = .Reuse(rightIndex - leftIndex)
	diffResults[rightIndex].currentPositionAct = .Old

	最后，还没有找到安插的位置，则
	originPositionAct = .Discard

	这部分代码在NSString+LTMorphingLabel的public func >>(lhs: String, rhs: String) -> [LTCharacterDiffResult]中实现了。
















第二阶段－－整体框架
今天终于进入到这个系列的第二个部分：怎么实现炫酷效果。一共有7款效果，我分成3类：
［基础款］Scale，Evaporate；
［粒子款］Sparkle，Burn，Anvil；
［其他款］Fall，Pixelate。
“一口吃不成胖子”，我还是会从基础款Scale讲起。我希望读者能看下工程，LTMorphingLabel+Evaporate.swift等六个文件，猜测是每个这样的Extension对应一个特效。对，确实如此。但是你要注意没有Scale对应的Extension。我正要说，Scale这个效果的实现是在LTMorphingLabel.swift中。所以呢，我在这章中只会讲解LTMorphingLabel.swift，其他复杂的效果这章不会涉及。
工作了段时间了，见过不少优秀代码，不论是日本人写的嵌入式c代码还是这个漂亮的swift界面代码，都有一个优秀的特质：有心有骨骼有血肉。
我先略谈什么是“心，骨骼，血肉”：
心脏：是活动的泵，同理我们Label在切换时那些如同火树银光的效果也需要一个泵来驱动 — displayLink:CADisplayLink就是安置在代码里的心脏，由它驱动整个炫酷的效果。
骨骼：骨骼支撑起整个物体，同时它也有活动关节。LTMorphingLabel的架构：
		骨骼1：LTEasing.swift：根据传入的进度（0-1），计算出对应效果的数值。比如easeOut，顾名思义就是出去减速。这个文件提供了算法，不推荐在这个阶段去看这个代码。
		骨骼2：NSString+LTMorphingLabel.swift：上一个章节就在解释这个文件，它算是实现了MorphingLabel的思路。如果想学习LTMorphingLabel这个文件一定要看懂，它算作是这个代码的灵魂了。
		骨骼3：LTCharacterLimbo.swift：定一个char显示位置，显示样式。
		骨骼4：LTEmitterView.swift：［粒子款］会用到。这个炫酷的效果会在接下来的第三章里讲解。
		骨骼5:LTMorphingEffect.swift：定义了所有的显示效果
 		骨骼6:LTMorphingLabel.swift：最核心代码部分。这里是所有效果的集散地，在这个文件里，它定义了一个周期里的六个阶段：［phaseStart］，［phaseAppear］，［phaseDisappear］， ［phaseDraw］，［phaseProgress］，［phaseSkipFrames］。大致什么意思呢：就是一个特效它从出现到它结束要经历：
			骨骼6.1:Start：［你可以做些准备工作］
			骨骼6.2:该Position上如果需要将旧字符消去，那么效果的自定义写在Disappear。
			骨骼6.3:该Position上如果需要加入新字符，那么新字符额外的特效（比如火焰）写在Appear。
			骨骼6.4:Draw：则是字符到底怎么显示，就在这里实现
			骨骼6.5:Progress：morphingProgress是Label特效的总进度，但是每个特效可能会有自己的进度，所以开发这个Progress实现定制化
			骨骼6.6:Skip：提供跳过几帧。
血肉：有了上面的架构每个特效比如：LTMorphingLabel+Evaporate.swift，需要把自己的效果写在XXXLoad中即可。

值得一提的是，平日里对多态通过继承的方式override，但是MorphingLabel的作者，采用的Extension的方式，eg：LTMorphingLabel+Evaporate.swift等，而且函数通过数组的方式放在progressClosures中。当然，这个架构方式在Morphing中是最合适的。我只是谈谈这种编程显而易见的优缺点：
优点：对于一个Lable，只需要一个实体对应，而且在使用时切换特效非常简单，就是设置morphingEffect: LTMorphingEffect即可；总而言之，符合切换概念。
缺点：代码易读性不高。我在通读LTMorphingLabel.swift几遍之后才理解startClosures灯XXXClosures的用意。

这一节主要是希望能给大家讲解下我解剖下的“牛”，我也在想怎么讲解会更易懂。但是，真的没有办法，我只能先把几块综合来谈谈，让大家对Morphing的架构有个初步映像再进入到下一章。Morphing这个代码确实挺有参考性，同时也很烧脑，涉及到String展示逻辑，Core Animation，swift，Morphing作者另辟蹊径的函数指针等等。我大概看了这个代码有7，8遍，将其中个人认为不太准确语义的命名调整了下，冗余的逻辑我也删除了。整理的代码放在我的GitHub上：https://github.com/zl00/LTMorphingLabel.git
炫酷特效触发机制：displayFrameTick
平日里喜欢看金星秀，注意到金星对演员常说的一句话：“开关一打开～～”。是的，这句话也同样可以运用到Morphing特效触发机制里，非常关键的一个总开关：text.set里的displayLink.paused = false。它就是所有特效的总开关，始于此也止于此，displayFrameTick的displayLink.paused = true时开关关闭。
总开关打开之后，会定时触发displayFrameTick执行。那displayFrameTick到底做了些什么呢？

1.初始化：它会根据效果持续时间morphingDuration计算出总共需要执行多少帧数totalFrames；
2.每执行一次都会更新morphingProgress，它是标志了动效进度。setNeedsDisplay这个函数非常重要，就是它触发了drawTextInRect的执行。而drawTextInRect里实现了字符的移动，出现，消失和特效。
3.同时，它也掌管了动效的结束，当动效时间到达则设置displayLink.paused = true来达到停止泵。

写到这里，我不得不说，这个逻辑写的漂亮，大呼看的过瘾。不拖沓不穿越，干净利索简约，很棒！！
看到这里的童鞋，可以跟着上面的思路再回顾下LTMorphingLabel.swift代码。边看代码，边运行，边修改一些值，再和预期的效果对比思考。这样做几次后一定会有所收获。
接下来一章，就跟着以上的思路阅读Scale特效。






第三阶段－－Scale
Scale特效阅读:Scale这个特效没有对应的LTMorphingLabel+Scale.swift.它在LTMorphingLabel.swift中实现的。
1.开始：设置MorphingLabel的text开始：
	1.1.diffResults = previousText >> (newValue ?? “”)：>>符号重载再NSString+LTMorphingLabel文件中实现，diffResults这个数组包含了每个位置上字符应该的操作。
	1.2.morphingProgress等标识动效进度的变量初始化
	1.3.setNeedsLayout实现了previousText中每个字符的位置和即将显示的text的每个字符的位置
	1.4.特效触发：
		1.4.1.displayLink.paused = false：这句代码是打开了动效总开关
		1.4.2.下面这句，是查找startClosures数组中是否实现了该动效对应phaseStart的函数，有则执行。再LTMorphingLabel中多处这样的XXXClosures的代码，在特效是Scale时，都没有实现XXXClosures，所以都是执行默认代码。
                if let closure = startClosures["\(morphingEffect.description)\(phaseStart)"] {
                        return closure()
                }
		
2.触发：经过1.之后，displayFrameTick被触发执行。
	2.1.准备工作：
	     if displayLink.duration > 0.0 && totalFrames == 0 {
            totalFrames = Int(ceil(morphingDuration / Float(displayLink.duration)))
            
            let totalDelay = Float((text!).characters.count) * morphingCharacterDelay
            totalDelayFrames = Int(ceil(totalDelay / Float(displayLink.duration)))
        }
		2.1.1.ceil(morphingDuration / Float(displayLink.duration)：动画持续时间➗每帧间隔时间，也就是动画需要执行多少帧。
		2.1.2.totalDelayFrames ［TODO］
	2.2.更新跟触发动画之行
		2.2.1.更新动画进度：morphingProgress += 1.0 / Float(totalFrames)
		2.2.2.下面的代码是触发执行动画
			if let closure = skipFramesClosures[ "\(morphingEffect.description)\(phaseSkipFrames)"] ｛
                   	 	if ++skipFramesCount > closure() {
                       			skipFramesCount = 0
                       	 		setNeedsDisplay()
                    		｝
			｝
			else {
				setNeedsDisplay()
			}
			这里的closure在Scale特效中没有实现，我略说下其意义，你可以利用它来实现跳过一些帧什么的。
			setNeedsDisplay会触发drawTextInRect执行

3.处理动画逻辑drawTextInRect
	3.1.以下代码是遍历所有的limbo
		let limbos: [LTCharacterLimbo] = limboOfCharacters()
        		for charLimbo in limbos ｛…}
	3.2.以下是绘制每个字符
		if isDefaultDrawing {
                let s = String(charLimbo.char)
                s.drawInRect(charRect, withAttributes: [
                    NSFontAttributeName: font.fontWithSize(charLimbo.size), NSForegroundColorAttributeName:textColor.colorWithAlphaComponent(charLimbo.alpha)
                    ])
            }
	3.3.这里有个知识点：String.drawInRect。可以查阅下其意思。
4.limboOfCharacters具体干了些啥？
	4.1.此位置原有的字符：该移动则移动，该删则删：limboOfOriginalCharacter中实现。略带一下，limboOfOriginalCharacter中用到了phaseDisappear，如果对disappear有特效就在此中实现。
	4.2.此位置填补过来的字符：如果不需要新建（则是4.1.的“该移动则移动”过来的字符），则不处理；如果需要新建则limboOfNewCharacter。其中，用到了phaseAppear，字符新建需要特效的就写在phaseAppear中。比如，burn特效就在其中实现了emitter效果。
好了，到目前为止，从整个流程上熟悉了MorphingLabel。
		








