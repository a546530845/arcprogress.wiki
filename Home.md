Welcome to the arcprogress wiki!
1.布局使用
 <com.zxg.arcprogress.widget.ArcProgress
        android:id="@+id/main_fgt_arc"
        android:layout_width="185dp"
        android:layout_height="185dp"
        android:layout_centerHorizontal="true"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="15dp"
        android:background="#60000000"
        zxg:arc_finished_color="#ffffff"
        zxg:arc_unfinished_color="#ffc9ba"
        zxg:arc_max="100"
        zxg:arc_progress="0"
        zxg:arc_angle="270"
        zxg:arc_inside_arc_stroke_width="2dip"
        zxg:circle_outside_circle_stroke_width="1dip"
        zxg:circle_stroke_color="#ffffff"
        zxg:arc_text_color="#ffffff"
        zxg:arc_text_size="30dip"
        zxg:arc_bottom_text="可借额度(元)"
        zxg:arc_bottom_text_size="12dip"
        zxg:arc_bottom_text_color="#ffaabb"
        zxg:two_marging_width="20dip"
        zxg:point_marging_arc_width="3dip"
        zxg:point_marging_text_width="3dip"
        zxg:is_need_twopoint="true"
        zxg:bottom_image="@mipmap/arcprogress_debt"
        zxg:point_image="@mipmap/arcprogress_fgt_point"
        />
2.属性详解
resources>
    <!--Arcprogress自定义属性-->
    <declare-styleable name="ArcProgress">
        <!--圆弧完成值-->
        <attr name="arc_progress" format="integer" />
        <!--设置圆环的最大值-->
        <attr name="arc_max" format="integer" />
        <!--控制圆环的闭合度-->
        <attr name="arc_angle" format="float" />
        <!--内圆弧的线粗细值-->
        <attr name="arc_inside_arc_stroke_width" format="dimension" />
        <!--外圆的线粗细值-->
        <attr name="circle_outside_circle_stroke_width" format="dimension" />
        <!--外圆环的颜色-->
        <attr name="circle_stroke_color" format="color" />
        <!--内圆弧未完成的颜色-->
        <attr name="arc_unfinished_color" format="color" />
        <!--内圆弧完成的颜色-->
        <attr name="arc_finished_color" format="color" />
        <!--金额文字大小-->
        <attr name="arc_text_size" format="dimension" />
        <!--金额文字颜色-->
        <attr name="arc_text_color" format="color" />
        <!--可借额度文字,底部显示-->
        <attr name="arc_bottom_text" format="string" />
        <!--可借额度文字大小-->
        <attr name="arc_bottom_text_color" format="color" />
        <!--可借额度文字颜色-->
        <attr name="arc_bottom_text_size" format="dimension" />
        <!--两个圆环之间的距离-->
        <attr name="two_marging_width" format="dimension" />
        <!--点和圆弧之间的距离-->
        <attr name="point_marging_arc_width" format="dimension" />
        <!--点和圆弧之间的距离-->
        <attr name="point_marging_text_width" format="dimension" />
        <!--是否需要小数点后两位-->
        <attr name="is_need_twopoint" format="boolean" />
        <!--底部图片-->
        <attr name="bottom_image" format="reference" />
        <!--底部图片-->
        <attr name="point_image" format="reference" />
    </declare-styleable>
</resources>
3.activity使用
public class MainActivity extends AppCompatActivity {
    private double money;

    private ArcProgress main_fgt_arc;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        main_fgt_arc = (ArcProgress) findViewById(R.id.main_fgt_arc);

        findViewById(R.id.tx1).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                money = 10000.00;
                main_fgt_arc.startDraw(20, money);
                //计算progress
            }
        });
        findViewById(R.id.tx2).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                money = 100000.55;
                //计算progress
                main_fgt_arc.startDraw(40, money);
            }
        });
        findViewById(R.id.tx3).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                money = 1000000.56;
                //计算progress
                main_fgt_arc.startDraw(60, money);
            }
        });
        findViewById(R.id.tx4).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                money = 1000000000.56;
                //计算progress
                main_fgt_arc.startDraw(80, money);
            }
        });
    }
}