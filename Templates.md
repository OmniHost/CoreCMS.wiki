Templates are created in phtml files and can contain a mix of php & html

From Version 1.7.2 Module Positions within templates can be programatically defined,
The page top, page bottom, column top, column left, column right, and column bottom will slowly be phased out to use the programatic option.

For Module Positions: your theme must have a config.json such as:
`{
    "extra_positions" : [
        "contact-left",
        "contact-right",
        "footer-social"
    ]
}`

in the template file : you can use the following example:
`<section id="contact">
        <div class="bg-color-com">
            <div class="container content-md g-heading-v7 text-center ">
                <h2 class="h2 g-mb-70 g-color-white"><em class="block-name">Contact us</em> Keep in touch</h2>

                <!-- form and contatc information -->
                <?php if ($this->modulepos->has('home-contact-left') && $this->modulepos->has('home-contact-right')): ?>
                    <div class="row">
                        <div class="col-md-9 col-sm-6 form no-side-padding">
                            <?php foreach ($this->modulepos->get('home-contact-left') as $_mpos): ?>
                                <?php echo $_mpos; ?>
                            <?php endforeach; ?>
                        </div>

                        <div class="col-md-3 col-sm-6 contact-list">
                            <?php foreach ($this->modulepos->get('home-contact-right') as $_mpos): ?>
                                <?php echo $_mpos; ?>
                            <?php endforeach; ?>

                        </div>
                    </div>
                <?php elseif ($this->modulepos->has('home-contact-left')): ?>
                    <?php foreach ($this->modulepos->get('home-contact-left') as $_mpos): ?>
                        <?php echo $_mpos; ?>
                    <?php endforeach; ?>

                <?php elseif ($this->modulepos->has('home-contact-right')): ?>
                    <?php foreach ($this->modulepos->get('home-contact-right') as $_mpos): ?>
                        <?php echo $_mpos; ?>
                    <?php endforeach; ?>
                <?php endif; ?>
            </div>
        </div>
    </section>`