# BeanShellDecideRule

For Heritrix 1.14.x, here is a simple BeanShellDecideRule that prints to
the stdout log (heritrix\_out.log) and and does not affect a decide
rules sequence because it returns PASS:  
  

    import org.archive.crawler.datamodel.*;

    import org.archive.net.*;


    decisionFor(Object curi) {

       print("beanshell_test  "+ curi);

       return self.PASS;

    }

  
  
